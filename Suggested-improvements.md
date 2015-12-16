* Note that we should aim for 32MB blocks to be somewhat futureproof; that's the current network limit anyway.  That means about 120,000 transactions (each one the median 250-byte tx).
* We can reduce the counter from 2 to 1 byte. After IBLT subtraction, all counters should be close to 0. If a few counters wrap around (unlikely), then we will probably to fine anyway.
* Possibly reduce txidbits to 4 bytes.

If we hit a false positive THEIRS, we won't notice. We will happily put it in the todo[THEIRS] and remove it from the iblt.

    	while ((t = diff.next(s)) != iblt::NEITHER) {
    		if (t == iblt::OURS) {
    			auto it = pool.tx_by_txid48.find(s.get_txid48());
    			// If we can't find it, we're corrupt.
    			if (it == pool.tx_by_txid48.end()) {
    				return false;

Here I suggest that we don't return false. Instead we should remove the todo and continue with next t. It was obviously a false positive OURS.

    			} else {
    				// Remove entire tx.
    				diff.remove_our_tx(*it->second->btx, s.get_txid48());
    				// Make sure we make progress: remove it from consideration.
    				if (!pool.tx_by_txid48.erase(s.get_txid48()))
    					return false;
    			}
    		} else if (t == iblt::THEIRS) {
    			// Gave us the same slice twice?  Fail.
    			if (!slices.insert(s).second) {
    				return false;
    			}
    			diff.remove_their_slice(s);

Here we would detect most false positives by checking that removing s actually removes it from the bucket we are expecting. 

    		}
    	}


* We should probably introduce a counter to ensure that we can never do too much work on an invalid IBLT.  For example, we can't "recover" more slices than there are buckets, so that might work.
* The hash function for txid48 should be siphash: it's fast, cryptographic, and designed for this usage.
* The function for deriving the 16-bit frag_off() should be far simpler than SHA, such as summing the three txid48 values.
* The hash function for IBLT bucket selection (based on txid48) should also be optimized.  Suggest trying:

```
    // 32 lower bits.
    hash1 = (u32)txid48;
    pos1 = hash1 % num_buckets;
    // We get remainder as a side effect of divide "for free" on most architectures.
    // Add in 16 upper bits and 16 lower bits.
    hash2 = (hash1 / num_buckets) + (u32)((txid48 >> 32) | ((txid48 & 0xFFFF) << 16);
    pos2 = hash2 % num_buckets;
    // Add in 32 upper bits.
    hash3 = (hash2 / num_buckets) + (u32)(txid48 >> 16);
    pos3 = hash3 % num_buckets;
```

* We should also consider removing the counter alltogether. We are not interested in knowing how many items there are in a cell. We're just interested in knowing if it's a pure cell or not. That is handled by keyHashSum (or fragid in the Rusty's implementation). A cell is pure if the keyHashSum matches the hash of the keySum (or txidbits). I (Kalle) suggest the following instead:

```
    txidbits 6 bytes | sliceindex 2 bytes | keyHashSum 2 bytes | value 64 bytes
```

This will total 74 bytes, which equals the current implementation of 72 + 2(count). We will get about the same result, but with a simpler implementation.

One issue remains: How do we know if it's a mempool-only or a block-only? We have two ways to deal with this:

1. If the we have the key in our mempool, we know it's a mempool-only, if not we know it's a block-only. 
2. We can use for example bytewise addition instead of bitwise XOR for the data, so that value != -value.

Both of these methods should work equally well. I tested method 2:

|                 | 4701 / 512   |                 | 57/8             |              |                 |                 |
|-----------------|--------------|-----------------|------------------|--------------|-----------------|-----------------|
| KeyHashSum size | with counter | without counter | with counter     | with counter | without counter | without counter |
| 0               | 0.457        |                 | inf, fail, 0.126 | 0.1186       |                 |                 |
| 1               | 0.059        | 0.0897          | 0.0603           | 0.0627       | 0.0716          | 0.0641          |
| 2               | 0.0566       | 0.057           | 0.0599           | 0.0637       | 0.0632          | 0.0588          |
| 3               | 0.0592       | 0.0604          | 0.0566           | 0.0635       | 0.0602          | 0.0618          |
| 4               |              | 0.0582          |                  |              | 0.0643          | 0.0602          |

I included two of each test run of 57/8 (57 cells, 8 diffs) because they seem to vary a bit. What I'm comparing is

1. Explicit counter with bitwise XOR and varying keyHashSum sizes
2. No counter with bytewise add and varying keyHashSum sizes. Some values are missing above because they either didn't work at all, or they were not tested at all.

I use an explicit sliceindex, and it will definately waste some space since most transactions are only a handfull of slices, but it's purpose is clear and we don't have to "guess" the purity of a cell since we're not overloading slice index with keyHashSum. With this design, we do not need the TODOs and can instead just iterate through the iblt and extract the first pure cell we find. 

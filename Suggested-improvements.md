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

* We should also consider removing the counter alltogether. We are not interested in knowing how many items there are in a cell. We're just interested in knowing if it's a pure cell or not. That is handled by keyHashSum (or fragid in the Rusty's implementation). A cell is pure if the keyHashSum matches the hash of the keySum (or txidbits). If the we have the key in our mempool, we know it's a mempool-only, if not we know it's a block-ony. I (Kalle) suggest the following instead:

```
    txidbits 6 bytes | sliceindex 2 bytes | keyHashSum 2 bytes | value 64 bytes
```

Here I use an explicit sliceindex, and it will definately waste some space since most transactions are only a handfull of slices, but it's purpose is clear and we don't have to "guess" the purity of a cell since we're not overloading slice index with keyHashSum. With this design, we do not need the TODOs and can instead just iterate through the iblt and extract the first pure cell we find. The downside is that we occupy 2 more bytes per cell. I guess it boils down to transmitted bytes vs simplicity. I tend to lean towards simplicity. I'll run some simulations on this idea to validate that it actually works...

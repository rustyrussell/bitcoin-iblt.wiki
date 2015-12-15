To get an overall idea on the IBLT process, see [this infographic](http://popeller.io/index.php/2015/10/09/bitcoin-block-propagation-with-iblt-infographic/). However, Rusty's version desrcibed on this page differs a bit from that infographic.

The central data structure is txslice. The key consists of txidbits and fragid. The value is contents. 

    txslice

     slice i of tx T
    +-------------------------------------------+ ...... +----+
    |               |               |                         |
    | txidbits      | fragid        | contents                |
    | 6 bytes       | 2 bytes       | 64 bytes                | Total 72 bytes
    |               |               |                         |
    | h(txid, salt) | h(txidbits)+i |                         |
    |               |               |                         |
    |               |               |                         |
    +-------------------------------------------+ ...... +----+

We slice a transaction by filling the `contents` field of as many slices as necessary to fit a varint followed by the linearized transaction.  The varint is the total number of slices for the transaction (which makes reassembly fast, at cost of a single byte).

The reason for hashing txid with a salt into txidbits is that using plain first 48 bits of txid here would make it vulnerable to deliberately generating two transactions that would generate the same keys. If the keys are the same, the slices for those transactions will end up in the exact same buckets and decoding would fail if both transactions are differences.

The reason for hashing txidbits into fragid is that it will provide us with a keyHashSum. keyHashSum is used to detect false positives when extracting differences.

The IBLT consists of an array of txslices (buckets in this context) and an equally big array of counters, one for each bucket. Adding a txslice to a bucket will bitwise XOR the whole 72 byte slice with the bucket and increase the counter by one.

## Recover block

First we remove all the transactions we expect in the block from the IBLT: (note, Rusty's implementation does this by building a second IBLT and subtracting the two, but that's silly):

    For each transaction:
         For each slice in that transaction:
              For each of the three buckets for that slice:
                   Subtract 1 from counter.
                   XOR slice from bucket.

This should give us an IBLT with very little in its buckets.  We want to extract all the transactions left over in the IBLT: these are transactions which we didn't know about which are in the block.  We also need to see if we guessed wrong, by removing a transaction which wasn't in the block at all.

We maintain two TODO arrays, roughly ordered by frag_offset:

    todo[OURS]: array of sets of bucket indices where count == -1
    todo[THEIRS]: array of sets of bucket indices where count == 1
    the arrays indices corresponds to the frag_offset (i) when frag_offset<=8, then they're grouped by exponent.

To recover the block:

    find a todo with lowest frag_offset. If there are both OURS and 
    THEIRS todos, we will select OURS, because we can peel off more 
    from the iblt using that todo. We want the smallest frag_offset 
    to reduce probability of hitting a false positive. A very high 
    frag_offset indicates that we probably have a false positive. A 
    false positive will have a frag_base at a random distance from 
    its fragid.
    
    if OURS 
    	Find the corresponding tx and add back all slices for 
        that tx (we were wrong: this tx is not in the block).
    if THEIRS
    	remove slice
    
    While removing/adding a slice, check the counter and add todos 
    accordingly as we go.

Finally:

    If the IBLT is NOT all zero counters and zeroed buckets, we have failed. 
    Reassemble the slices into transactions; if we're missing slices we failed.
    If the transactions do not merkle correctly into the block header, we failed.

## Suggested improvements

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

To get an overall idea on the IBLT process, see [this infographic](http://popeller.io/index.php/2015/10/09/bitcoin-block-propagation-with-iblt-infographic/). However, Rusty's version descibed on this page differs a bit from that infographic.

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

The reason for hashing txid with a salt into txidbits is that using plain first 48 bits of txid here would make it vulnerable to deliberately generating two transactions that would generate the same keys. If the keys are the same, the slices for those transactions will end up in the exact same buckets and decoding would fail if both transactions are differences.

The reason for hashing txidbits into fragid is that it will provide us with a keyHashSum. keyHashSum is used to detect false positives when extracting differences.

The IBLT consists of an array of txslices (buckets in this context) and an equally big array of counters, one for each bucket. Adding a txslice to a bucket will bitwise XOR the whole 72 byte slice with the bucket and increase the counter by one.

## Recover block

    todo[OURS]: array of sets of bucket indices where count == -1
    todo[THEIRS]: array of sets of bucket indices where count == 1
    the arrays indices corresponds to the frag_offset (i) when frag_offset<=8, then they're grouped by exponent.
    
    recover block:
    
    For each bucket
    	subtract slices
    For each bucket
    	subtract count
    	if count == 1
    		add bucket index to todo[THEIRS]
    	if count == -1
    		add bucket index to todo[OURS]
    
    find a todo with lowest frag_offset. If there are both OURS and 
    THEIRS todos, we will select OURS, because we can peal off more 
    from the iblt using that todo. We want the smallest frag_offset 
    to reduce probability of hitting a false positive. A very high 
    frag_offset indicates that we probably have a false positive. A 
    false positive will have a frag_base at a random distance from 
    its fragid.
    
    if OURS 
    	Find the corresponding tx and add back all slices for 
        that tx.
    if THEIRS
    	remove slice
    
    While removing/adding a slice, check the counter and add todos 
    accordingly as we go.

Rusty, could you please fact check this?

## Suggested improvements

* We can reduce the counter from 4 to 1 byte. After IBLT subtraction, all counters should be close to 0. If a few counters wrap around (unlikely), then we will probably to fine anyway.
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
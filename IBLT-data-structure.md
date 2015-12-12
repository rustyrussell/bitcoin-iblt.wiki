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
    
    find a todo with lowest frag_offset. If there are both OURS and THEIRS todos, we will select OURS, because we can     peal off more from the iblt using that todo.
    
    if OURS 
    	Find the corresponding tx and add back all slices for that tx.
    if THEIRS
    	remove slice
    
    While removing/adding a slice, check the counter and add todos accordingly.

Rusty, could you please fact check this?
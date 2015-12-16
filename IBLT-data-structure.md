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

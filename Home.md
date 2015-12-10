# Welcome to the bitcoin-iblt wiki!

This describes efforts to merge IBLT & weak blocks into bitcoin-core.

## The Plan

1. Add a new nService bit (26) to indicate this node supports our experiment.
2. Add a new message "wblock", encoded as follows: `[prev-weak-block]
   [num-references][references]
   [rawtxs]
   [ibltseed]
   [fee-hint]
   [added-set]
   [removed-set]
   [iblt-size][iblt-buckets]
   [ordering-info]`
3. To start with, we encode a block without IBLT or weak blocks:
   - prev-weak-block as all 0xFF, num-references 0, rawtxs as the actual transactions in the block, ibltseed as 128-bits of 0s, fee-hint as 0, added and removed sets as empty (two 0 bytes each), iblt-size as 0, and ordering-info as 0.
4. Once this works between peers, we need to figure out a proper format for ordering-info (run-length-encoding?), and implement IBLT as per bitcoin-iblt source.
5. In parallel, we can implement weak blocks, using the same format.


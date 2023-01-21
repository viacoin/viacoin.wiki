Bitcoin block time is 10 minutes
consensus.nPowTargetTimespan = 14 * 24 * 60 * 60; // two weeks
consensus.nPowTargetSpacing = 10 * 60;

Viacoin block time is 24 seconds
Viacoin consensus.nPowTargetSpacing = 1 * 24;
What should be the consensus.nPowTargetTimespan?


### nPowTargetSpacing
Consensus.nPowTargetSpacing is the amount of time that must pass between blocks for a block to be considered valid. It is used to control the speed at which new blocks are added to the blockchain and to ensure that blocks are not being added too quickly. This helps ensure that the blockchain remains secure and the network functions properly.

```
Bitcoin consensus.nPowTargetSpacing = 10 * 60;

Viacoin consensus.nPowTargetSpacing = 1 * 24;
```

A couple of years ago, around 2016, I wondered why Bitcoin consensus.nPowTargetSpacing = 10 * 60 instead of Bitcoin consensus.nPowTargetSpacing = 600, because isn't it basically the same?

The answer is a bit more complex.

The 10 * 60 parameter for Bitcoin consensus.nPowTargetSpacing ensures that blocks are added to the blockchain at consistent intervals of about 10 minutes. This incentivizes miners to mine at a steady pace since the difficulty of finding the next block increases if blocks are added too quickly. This helps ensure the network's stability and security and provides a predictable rate of adding new blocks. 

By contrast, if Bitcoin consensus.nPowTargetSpacing were set to 600, it would be much more difficult to detect the network's natural cycles and make the necessary adjustments regularly. Therefore, the 10 * 60 parameter helps keep the network secure, reliable, and predictable.

By setting the nPowTargetSpacing to 10 * 60, Bitcoin ensures that the intervals between blocks are consistent and predictable. This makes it easier to detect deviations from the normal block time and make necessary adjustments more quickly. This helps ensure that mining difficulty is adjusted regularly to maintain network security and discourage malicious actors. By contrast, setting the nPowTargetSpacing to 600 would make it much more difficult to detect any deviations in block time due to the much larger interval between blocks. This would make it difficult for the network to make necessary adjustments as needed, leaving it vulnerable to potential attacks or other issues.


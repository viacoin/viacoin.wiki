**Bitcoin block time is 10 minutes**
consensus.nPowTargetTimespan = 14 * 24 * 60 * 60; // two weeks
consensus.nPowTargetSpacing = 10 * 60;

**Viacoin block time is 24 seconds**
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


### nSubsidyHalvingInterval
Consensus.nSubsidyHalvingInterval refers to the amount of blocks that must be mined before the block reward is halved. This helps ensure the gradual deflation of Bitcoin and encourages miners to continue mining at a steady rate. The nSubsidyHalvingInterval helps regulate how quickly coins are created and acts as an inflation stabilizer. 

For bitcoin, it is set at 210000 blocks, meaning that after every 210000 blocks, the block reward for miners is halved. This incentivizes miners to maintain a steady block production rate, even when the reward is lower, and helps stabilize Bitcoin's inflation rate.

FAQ: Are bitcoin block rewards halved every 4 years?
Yes, and no, just not exactly. The block reward is halved after every 210000 blocks, which is roughly every 4 years. However, it is important to note that the exact time frame can vary depending on the block production rate.


**Viacoin consensus.nSubsidyHalvingInterval** is set to **657000** blocks because it needs to consider **Viacoin's 25x faster** block time **than bitcoin**. Since blocks are added to the Viacoin blockchain much more quickly than Bitcoin's blockchain, the nSubsidyHalvingInterval needs to be set to a higher number to ensure that the block reward is halved at a consistent rate.

This helps stabilize Viacoin's inflation rate and incentivizes miners to maintain a steady block production rate even when the reward is lowered. Furthermore, the higher nSubsidyHalvingInterval ensures that the block reward is halved at a rate still suitable for the shorter block time of Viacoin.

**FAQ: When does Viacoin block rewards halves?**

nSubsidyHalvingInterval * block time in seconds 
657000 * 24 = 15768000 seconds which is **roughly every 6 months**. Yes, that's right, roughly every 6 months. However, it is important to note that the exact time frame can vary depending on the block production rate.

Viacoin's nSubsidyHalvingInterval is set to 657000 blocks, which results in a block reward halving every 6 months. This is significantly faster than Bitcoin's nSubsidyHalvingInterval of 210000 blocks, which results in a block reward halving every 4 years. This faster halving schedule for Viacoin results in a more rapid reduction of the coin supply, leading to a lower overall inflation rate. This is beneficial for maintaining the currency's long-term value, as a lower inflation rate is likely to result in less volatility in the coin's value. 

Additionally, this faster halving schedule provides greater certainty for miners and investors regarding the coin's monetary policy, which can lead to more stability in the coin's value. Thus, Viacoin's nSubsidyHalvingInterval is better than Bitcoin's nSubsidyHalvingInterval when considering the emission/inflation rate.


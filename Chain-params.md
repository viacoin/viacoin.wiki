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

### nPowTargetTimespan
nPowTargetTimespan refers to the amount of time in which a certain number of blocks should be added to the blockchain. It helps regulate the block difficulty so that blocks can be added to the blockchain consistently and predictably. The nPowTargetTimespan also ensures that the difficulty does not become too low or too high.

If the difficulty were too low, the network would be vulnerable to malicious actors, and if it were too high, it would become increasingly difficult to add new blocks. By setting the nPowTargetTimespan to a specific window, the network can ensure that the difficulty remains at an appropriate level, making it possible for new blocks to be added regularly and securely.

Bitcoin's consensus.nPowTargetTimespan = 14 * 24 * 60 * 60; // two weeks

The 14 * 24 * 60 *60 parameter for Bitcoin's consensus.nPowTargetTimespan is set to ensure a consistent flow of new blocks. This parameter is broken down into 14 days, 24 hours, 60 minutes, and 60 seconds. Using this parameter, the network can ensure that blocks are added at a more steady rate. Additionally, it helps regulate the block difficulty so that it does not become too low or too high. This allows for a more efficient and secure flow of blocks, making it difficult for malicious actors to gain an advantage on the network.

Viacoin's consensus.nPowTargetTimespan is set to 14 * 24 * 60 * 60, the same as Bitcoin's consensus.nPowTargetTimespan. This is because Viacoin has a faster block time of 24 seconds than Bitcoin's 10 minutes. To ensure that the block difficulty remains at an appropriate level while considering the faster block time, Viacoin's consensus.nPowTargetTimespan is set to the same as Bitcoin's.

### fPowAllowMinDifficultyBlocks
bitcoin Consensus.fPowAllowMinDifficultyBlocks = false

viacoin Consensus.fPowAllowMinDifficultyBlocks = false

Consensus.fPowAllowMinDifficultyBlocks helps regulate the difficulty of finding a new block. Setting it to false prevents blocks with low difficulty from being added to the blockchain. This helps protect the network from malicious actors who could potentially exploit the network by creating blocks with low difficulty. Setting the fPowAllowMinDifficultyBlocks to false provides an additional layer of security for the network, ensuring that the network remains secure and reliable.

### fPowNoRetargeting
Consensus.fPowNoRetargeting helps regulate the difficulty of finding a new block. Setting it to false allows for the difficulty of adjusting with each new block. This helps ensure that the difficulty of finding a new block remains at an appropriate level for the blockchain, allowing for a consistent and secure flow of blocks.

Additionally, setting the fPowNoRetargeting to false helps protect the network from malicious actors who could potentially exploit the network by creating blocks at a lower difficulty. Setting this parameter to false ensures that the difficulty of finding new blocks remains appropriate, adding an additional layer of security for the network. They are both set to false for Viacoin & Bitcoin.

### nRuleChangeActivationThreshold
Consensus.nRuleChangeActivationThreshold is a parameter defined in the Bitcoin Core and Viacoin Core source code, which defines the minimum number of blocks that must be mined before a new rule can take effect. This parameter is a key component of the consensus mechanism for distributed ledger systems, such as Bitcoin and Viacoin, which allows them to manage the rules of the network amongst all its stakeholders. Essentially, the network must reach a consensus by having a majority of the miners agree to a new rule before it can be activated and enforced across the network. 

This ensures that the network remains secure and that only changes with consensus can be made, preventing invalid transactions and other fraudulent activity by setting the nRuleChangeActivationThreshold parameter, essentially setting a minimum amount of confirmation that must take place before a new rule can come into effect.

Viacoin's consensus.nRuleChangeActivationThreshold is set to 8100, while Bitcoin's is set to 1815, because they need to consider their different block times. The nRuleChangeActivationThreshold helps regulate how quickly a new rule can be applied. Because Viacoin has a much faster block time (24 seconds) compared to Bitcoin (10 minutes), it needs a higher nRuleChangeActivationThreshold to ensure that the network reaches a consensus and that the new rule is securely enforced. This is why Viacoin's nRuleChangeActivationThreshold is set to 8100, while Bitcoin's is set to 1815.

The Consensus.nRuleChangeActivationThreshold is a parameter of Bitcoin Core’s consensus rules that acts as a minimum support requirement for a soft fork to be activated. Specifically, it is the number of blocks out of the last 2016 blocks, after which the new consensus rules will be enforced if the support (measured as the proportion of blocks signaling support to those signaling non-support) is greater than the threshold (~95%). The soft fork will not be activated if the support is less than the threshold. This mechanism is designed to ensure that a new soft fork consensus rule is only activated when there is strong consensus among miners and discourages miners from gaming the process.

Bitcoin consensus.nRuleChangeActivationThreshold = 1815
The formula for calculating the Consensus.nRuleChangeActivationThreshold is as follows: 
Consensus.nRuleChangeActivationThreshold = ceiling(2016 * 0.95)

Where 0.95 is the activation threshold (~95%), and 2016 is the number of blocks in a period. 
Therefore, Consensus.nRuleChangeActivationThreshold = 1815

You may wonder where the "2016" blocks come from. It comes from the "nMinerConfirmationWindow"

Now the Consensus.nRuleChangeActivationThreshold is a parameter of Viacoin Core’s consensus rules that acts as a minimum support requirement for a soft fork to be activated. Specifically, it is the number of blocks out of the last 8064 blocks, after which the new consensus rules will be enforced if the support (measured as the proportion of blocks signaling support to those signaling non-support) is greater than the threshold (~75%). The soft fork will not be activated if the support is less than the threshold. This mechanism is designed to ensure that a new soft fork consensus rule is only activated when there is strong consensus among miners and discourages miners from gaming the process.

For Viacoin, the "8064" blocks also come from the nMinerConfirmationWindow, which is set to 8064.

Viacoin consensus.nRuleChangeActivationThreshold = 8100
The formula for calculating the Consensus.nRuleChangeActivationThreshold is as follows: 
Consensus.nRuleChangeActivationThreshold = ceiling(10800 * 0.75)
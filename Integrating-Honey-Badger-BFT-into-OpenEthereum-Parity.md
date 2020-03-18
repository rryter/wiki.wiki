# The Honey Badger Consensus Block Generation Process

![Parity Block Generation](https://github.com/dforsten/docs/blob/master/images/hbbft_block_gen.png)

## Starting a new Epoch

There is no fixed time between blocks in the Honey Badger protocol. For blocks to be generated the process needs to be triggered by defining certain rules.

Currently defined triggers:

* A certain threshold value for number of transactions in the queue
* Received proposals from >f other validators

New transactions are added to the queue either through direct RPC calls to the node or through the Client via gossip protocols from other nodes. The Honey Badger Parity Consensus Engine observes the TransactionQueue to initiate a Consensus Epoch if a defined threshold value is reached.

At the same time the Honey Badger Parity Consensus Engine listens to consensus protocol messages. Some nodes will cross the threshold to initiate a new Epoch before others. A node will join a consensus Epoch in case the number of proposals received from other nodes exceeds the defined tolerance for faulty nodes.

## Honey Badger Consensus

After a new Consensus Epoch has been triggered the Honey Badger Consensus Engine will choose B/N transactions to propose and runs through the Honey Badger consensus protocol until it reaches consensus on a set of transactions.

Once the consensus is reached the Honey Badger Consensus Engine will inform the Miner to create a block and initiate the sealing process.

## Sealing and Import to the Chain

Once the Miner initiated sealing the Honey Badger Consensus Engine will attempt to seal the block with a threshold signature of all nodes which contributed to the block. After that signature has been received it will once again inform the Miner which will seal the block and import it into the Chain.

# Implementation Strategies

Trying to solve too many problems at the same time leads to chaos and frustration, especially with a complex code base like Parity. Divide the original problem into smaller sub-problems and solve them in isolation instead!

> The purpose of a good architecture is to defer decisions, delay decisions. The job of an architect is not to make decisions, the job of an architect is to build a structure that allows decisions to be delayed as long as possible. Why? Because when you delay a decision, you have more information when it comes time to make it. 
> - `"Clean Architecture", Robert C. Martin`
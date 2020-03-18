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
`"Clean Architecture", Robert C. Martin`

## A Word on Developer Productivity

Similar to any creative profession programming requires a myriad of iterations to achieve high quality results. It is therefore critical to remove obstacles to keep developers in the flow.

One key metric is Turnaround Time - the time it takes from changing a line of code to seeing the result of the change. Let us take a look at Turnaround Times with the Parity code base.

Measured in the best-case scenario of a fast desktop(Intel 9900K at 5GHz CPU, M2 SSD), apply appropriate multipliers for your development environment.
Measurements relate to a single line change to a source file in the "ethcore" crate:

* "cargo build" in the base parity-ethereum folder
    * 60s
* "cargo test" in the "ethcore" folder (measured until first test starts)
    * 25s
* "cargo test" in a dedicated crate importing "ethcore" (measured until first test starts)
    * 12s

Studies have shown that Turnaround Times significantly above 10s will make people lose focus and switch to other tasks - seriously impeding creativity and productivity.

The preferred workflow for developing in the Parity code base is therefore test-driven in a dedicated crate importing ethcore and using dependency injection if necessary.

> In discussions with Parity developers it was acknowledged that this is a problem, and the situation has significantly improved, "crate test" still took about 40s early last year(2018), many libraries have been moved out of ethcore into dedicated crates.  
The workflow recommended by Parity developers was to not compile and run tests locally, but to use "cargo check" and the CI/CD tool pipeline instead, switching to a different task to avoid downtime. Personally I am very much opposed to such a workflow, developers should be running tests on their local machines within a reasonable Turnaround Time of ideally not much more than 10s.

## Test-First Approach

The poanetwork hbbft implementation runs very stable in its net simulator environment. A sensible incremental next step will be to make it work in the Parity test environment, producing actual blocks on the Chain.

Focus on setting up an efficient development and test environment first.

* Create a new crate for the hbbft implementation, depending on the ethcore crate.
* Adjust public visibility of modules in the ethcore crate to enable implementing the Honey Badger Consensus Engine in a dedicated crate.
* Use dependency injection to instantiate the Engine in ethcore if necessary.
* Make tests including consensus messages between multiple clients work.
* Run integration tests as already implemented in the hbbft repository, but in the Parity testing environment.

Apart from providing the fastest Turnaround Times that approach also incentivizes a more modular approach using interfaces rather than accessing ethcore data structures directly. It should also keep the potential for conflict lower compared to implementing the code directly in the ethcore crate.

> Once hbbft works in the Parity test environment as stable as in the hbbft net simulator we can make the next logical step and make it work in the production Parity client environment.

## Peer-to-Peer Communication

From the "Parity + hbbft" document:

> Hbbft nodes need to exchange low-latency high-bandwidth targeted (i.e. not gossip or multicast) messages to be efficient. These will need to be direct (or two- or three-hop) connections.
That networking functionality can either be integrated in Parity itself, or live in a separate crate (see e.g. Hydrabadger).
In either case, we need to make sure that when the validator set is about to change, the new validators establish connections to each other.

An additional option would be to extend the Parity "Client" interface to allow for direct messaging between peers. This approach has a certain elegance to it. Changing the Client interface, especially adding the necessary peer id as argument to the handle_message() function will come with some challenges. If that is possible without major pain it could very well be worth the effort.

Pros:

* Only one connection/port to peers, handling all necessary messages
    * Uses existing support for consensus messages in the Client implementation

Cons:

* Client needs to assure connection to other validators
    * May require adaptations to the Client's current behavior
* Extensive modifications/optimizations will increase the potential for merge conflicts
* The Engine interface's handle_message() function does not include the peer id
    * The peer id is however available on call to on_consensus_packet()

> For the initial test implementation extending the Client may be the most straight-forward approach, while down the line having a dedicated high-performance network communication library may be the optimal route.

# Parity Test Network Setup Procedure

We need to generate:

* Parity validator node configs
* Chain spec

For the Parity integration there is a command line tool available in the parity fork at https://github.com/lab10-coop/parity-ethereum/tree/df-synckeygen-contract/ethcore/engines/hbbft/hbbft_config_generator.

This tool generates node configs and a JSON file for initializing the Genesis Block with HBBFT key generation data for the initial validator set.

On the hbbft branch of the "posdao-contract" repository the "scripts/make_spec_hbbft.js" script reads that JSON file, compiles and initializes the POSDAO contracts and generates a spec_hbbft.json file to start a hbbft test network.

In the "honey-badger-testing" repository there is a Python script at "testnet/setup_testnet.py" which automates the process and copies the relevant files into per-node subdirectories. That repository also contains a handful of scripts to start these validator nodes along with a rpc node.
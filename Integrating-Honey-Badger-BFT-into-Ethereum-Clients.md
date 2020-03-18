# Integrating with hbbft

[hbbft](https://github.com/poanetwork/hbbft) is a library written in Rust implementing the [Honey Badger BFT Consensus Protocol](https://eprint.iacr.org/2016/199.pdf).
It differs substantially from other consensus protocols available in the OpenEthereum/Parity and go-ethereum clients.

From the perspective of the Ethereum client some of the main requirements are:

* Direct messaging between Validators
    * For high performance and reliable delivery
    * Connections to all other validators need to be kept alive
    * Messages not sent due to connection issues need to be stored and sent on reconnection
    * Messaging state needs to be persisted for the current block and restored after client shutdown/startup
        * Otherwise nodes rebooting or shut down deliberately (e.g. for updates) will be counted as faulty, potentially blocking chain progress
* Full control over block creation
    * The block is finalized in the instant validators agree on which transactions to include
* Key Generation
    * hbbft requires the validators to negotiate keys for threshold encryption
        * Needs to be available in the Genesis block
        * Needs to be re-negotiated before every validator set change
* Block generation triggers
    * No fixed frequency
    * Validator needs to join if 1/3 of other validators initiated a new block
    * Validator needs to initiate a new block when transactions are available on the queue

# Integrating with POSDAO Contracts

For managing validators we need at least two sets of data in a contract on-chain:

* The current set of validators
* The data to generate threshold encryption keys for the current validators

This data has to be available as soon as Honey Badger BFT starts, usually starting with the Genesis block. It is provided by the ["KeyGenHistory" contract](https://github.com/poanetwork/posdao-contracts/blob/hbbft/contracts/KeyGenHistory.sol).

Unlike Aura hbbft requires two phases per epoch, one phase of regular operation, another for key generation. Only when key generation is finished the next epoch can start, as illustrated in this diagram:

![Honey Badger BFT Epoch transitions](https://github.com/dforsten/docs/blob/master/images/hbbft_epochs.png)

# Relevant Repositories

* The [Rust hbbft crate](https://github.com/poanetwork/hbbft)
    * Using a [Rust threshold encryption](https://github.com/poanetwork/threshold_crypto) library          
* [Parity including the hbbft Engine](https://github.com/lab10-coop/parity-ethereum)
    * Use the `df-synckeygen-contract` branch for most current code
* The [POSDAO contracts repository](https://github.com/poanetwork/posdao-contracts)
    * Use the `hbbft` branch
* The Honey Badger BFT Parity [Test Network setup and testing](https://github.com/lab10-coop/honey-badger-testing) repository

# Relevant Documents

* [Parity + hbbft](https://hackmd.io/_Gg__CJCRleryPv8yxC8DA)
* [Parity + hbbft + POSDAO](https://hackmd.io/xrFBrWiZRHGnZLHGO21y1A)
            
# Integrating with hbbft

`hbbft` is a library implemented in Rust implementing the [Honey Badger BFT Consensus Protocol](https://eprint.iacr.org/2016/199.pdf)
It differs substantially from other consensus protocols available in the OpenEthereum/Parity and go-ethereum clients.

From the perspective of the Ethereum client some of the main requirements are:

* Direct messaging between Validators
    * For high performance and reliable delivery
    * Privileged connections to all other validators need to be kept alive
    * Messages not sent due to connection issues need to be stored and sent on reconnection
    * Messaging state needs to be persisted for the current block and restored after client shutdown/startup
        * Otherwise nodes rebooting or shut down deliberately (e.g. for updates) will be counted as faulty, potentially blocking chain progress
    * Full control over Block creation
        * The Block is finalized in the instant validators agree on which transactions to include
    * Key Generation
        * hbbft requires the validators to negotiate keys for threshold encryption
            * Needs to be available in the Genesis Block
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
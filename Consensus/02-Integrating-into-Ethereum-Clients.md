# Integrating with hbbft

[HBBFT](https://github.com/poanetwork/hbbft) is a library written in Rust implementing the [Honey Badger BFT Consensus Protocol](https://eprint.iacr.org/2016/199.pdf).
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

Unlike AuRa, HBBFT requires two phases per epoch, one phase of regular operation, another for key generation. Only when key generation is finished the next epoch can start, as illustrated in this diagram:

![Honey Badger BFT Epoch transitions](https://github.com/dforsten/docs/blob/master/images/hbbft_epochs.png)

In the following sections we describe these interactions with the POSDAO contracts in more detail.

## Definitions

`Current Validator Set`: Validators active in the current epoch.

`Candidate Validator Set`: Validators available for the next epoch.

`Pending Validator Set`: Validators chosen for the next epoch.

## Initial Chain Spec

Needs to contain all information to start with the initial validator set, including KeyGenHistory contract state.

For the Parity implementation the `hbbft_config_generator` tool generates a JSON data file which is read by `scripts/make_hbbft.js` in the posdao-contracts repository. The generated chain spec file includes the KeyGenHistory contract initialized with all Parts and Acks messages required to generate the required threshold encryption keys.

## Phase 1: Regular Block Creation

The `pendingValidators` set returned by the `ValidatorSet` contract is empty in this phase, while the current validator set produces blocks according to the rules set in the chain spec.

All clients call `BlockReward` and `Random` contracts for every block (as system calls). More specifically:

* `BlockRewardHbbft` contract: `reward()` should be called by the system when a block is finalized. If it happens to be the one that signifies the start of the transition to a new epoch then the upcoming validators (`pendingValidators`) are also elected via a call to `newValidatorSet()` function of `validatorSet` contract.

*`RandomHbbft` contract: `currentSeed()` returns the current random seed and can be called by all clients.

Expected side-effects:

* The calls to `BlockReward` contract should check if a new pending validator set should be selected.

For all clients, not only current validators, to be able to call the `RandomHbbft` contract the random number has to be stored with the block (possibly in the block header).

Candidate validators poll if they have become part of the `Pending Validator Set`. They do so by checking the `isPendingValidator` view function of the `ValidatorSet` contract.

## Transition 1: Start KeyGen

Triggered by: The calls to the `BlockReward` contract, when the conditions to initiate the transition to a new epoch has been met.

Expected side-effects:

* The pending validators are selected from the candidate validator pool
* The `pendingValidators` call will return the list of pending validators at this point and through phase 2

## Phase 2: KeyGen

Candidate validators detect that they are chosen into the pending validator set and start submitting "Parts" and "Acks" to the KeyGenHistory contract.

## Transition 2: Next Epoch Starts

Triggered by: The Parity client when the hbbft engine has enough information to generate the threshold encryption keys.

All Parity clients make a system call to the `finalizeChange()` function in the `ValidatorSet` contract to make the pending validators the current validators.

Expected side-effects:

* The current active validators need to be replaced with the `pendingValidators`.
* The `pendingValidators` set must be cleared.
* The `KeyGenHistory` contract data has to be cleared.
* The epoch counters i.e. `stakingEpoch` and `stakingEpochStartBlock` should be incremented.

# Relevant Repositories

* The [Rust hbbft crate](https://github.com/poanetwork/hbbft)
    * Using a [Rust threshold encryption](https://github.com/poanetwork/threshold_crypto) library          
* [OpenEthereum including the hbbft Engine](https://github.com/artis-eco/openethereum)
    * Use the `df-synckeygen-contract` branch for most current code
* The [POSDAO contracts repository](https://github.com/poanetwork/posdao-contracts)
    * Use the `hbbft` branch
* The Honey Badger BFT OpenEthereum [Test Network setup and testing](https://github.com/lab10-coop/honey-badger-testing) repository
* The ARTIS [Honey Badger BFT test network](https://github.com/artis-eco/hbbft1)

# Relevant Documents

* [Parity + hbbft](https://hackmd.io/_Gg__CJCRleryPv8yxC8DA)
* [Parity + hbbft + POSDAO](https://hackmd.io/xrFBrWiZRHGnZLHGO21y1A)
* [Integrating Honey Badger BFT into OpenEthereum](https://github.com/artis-eco/wiki/wiki/Integrating-Honey-Badger-BFT-into-the-OpenEthereum-Client)
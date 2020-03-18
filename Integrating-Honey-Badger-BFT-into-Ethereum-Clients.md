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

In the following sections we describe these interactions with the POSDAO contracts in more detail.

## Definitions

`Current Validator Set`: Validators active in the current epoch.

`Candidate Validator Set`: Validators available for the next epoch.

`Pending Validator Set`: Validators chosen for the next epoch.

## Initial Chain Spec

Needs to contain all information to start with the initial validator set, including KeyGenHistory contract state.

The `hbbft_config_generator` tool included in the Parity hbbft engine implementation generated a JSON data file which is read by `scripts/make_hbbft.js` in the posdao-contracts repository. The generated chain spec file includes the KeyGenHistory contract initialized with all Parts and Acks messages required to generate the required threshold encryption keys.

## Phase 1: Regular Block Creation

The `pendingValidators` set returned by the `ValidatorSet` contract is empty in this phase, while the current validator set produces blocks according to the rules set in the chain spec.

All clients call `BlockReward` and `Randomness` contracts for every block (as system call).

**TBD**: Which functions specifically should be called in these contracts?

Expected side-effects:

* The calls to `BlockReward` and/or `Randomness` contracts should check if a new pending validator set should be selected.

For all clients, not only current validators, to be able to call the Randomness contract the random number has to be stored with the block (possibly in the block header).

Candidate validators poll if they have become part of the `Pending Validator Set`. They do so by checking the `isValidator` mapping of the `ValidatorSet` contract.

## Transition 1: Start KeyGen

Triggered by: The calls to the `BlockReward` contract, when the conditions to initiate the transition to a new epoch has been met.

Expected side-effects:

* Pending validators are selected from the candidate validator pool
* The `pendingValidators` call will return the list of pending validators at this point and through phase 2

## Phase 2: KeyGen

Candidate validators detect that they are chosen into the pending validator set and start submitting "Parts" and "Acks" to the KeyGenHistory contract.

Transition 2: Next Epoch Starts

Triggered by: The Parity client when the hbbft engine has enough information to generate the threshold encryption keys.

All Parity clients use system calls to call a function in the `ValidatorSet` contract to make the pending validators the current validators.

**TBD**: Which functions specifically should be called?
finalizeChange() should be called

Expected side-effects:

* The current active validators need to be replaced with the `pendingValidators`
* The `pendingValidators` set must be cleared
* The `KeyGenHistory` contract data has to be cleared
* The epoch counters should be incremented

## Reference

Setting new validators:

The blockReward contract calls `newValidatorSet()`. 

Side effects:


(`emitInitiateChangeCallable()` should return True)

One validator node must call `emitInitiateChange()` which should emit an `InitiateChange` event and  pass a new validator set to the validator nodes! 

(`emitInitiateChangeCallable()` should return False)

Side effects:
 - `validatorsToBeFinalized()` should return the new set of validators and true (new epoch)
 - `getPools()` (belongs to the staking contract) should return the pending validators


Now `finalizeChange()` can be called by the system at the beginning of a block (before all the block transactions).

Side effects:
 - `getValidators()` should return the new set
 - `getPreviousValidators()` should return the previous validator set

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
            
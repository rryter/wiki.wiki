## Install Parity

Install a parity node `> 2.2.7-stable` as described [here](https://wiki.parity.io/Setup).

LUKSO L14 requires Constantinople transitions (included in parity > 2.2.7-stable):

* eip145Transition
* eip1052Transition
* eip1283Transition
* eip1014Transition

## Run with LUKSO L14 chain spec

Run your parity node and connect to the LUKSO L14 test network using:
 
`$ parity --chain spec.json --bootnodes <ENODE>`

where the <[ENODE](https://github.com/lukso-network/lukso-chain-spec/blob/l14/bootnodes.txt)> needs to copied and [spec.json](https://github.com/lukso-network/lukso-chain-spec/blob/l14/spec.json) have to be downloaded from the [l14](https://github.com/lukso-network/lukso-chain-spec/tree/l14) branch of the `lukso-chain-spec` repository.
 
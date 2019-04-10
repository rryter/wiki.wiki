## Install Parity

Install a parity node as described [here](https://wiki.parity.io/Setup).
L14 runs with the Constantinople transitions

* eip145Transition
* eip1052Transition
* eip1283Transition
* eip1014Transition

Parity supports these transitions from version 2.2.7-stable.

## Run with L14 chain spec

To run a parity node that connects and syncs to the L14 network start parity
with
 
`parity --chain spec.json --bootnodes BOOT_NODE`

where the enode can be found [here](https://github.com/lukso-network/lukso-chain-spec/blob/l14/bootnodes.txt)

where spec.json has to be retrieved from the l14 branch of the lukso-chain-spec repository. You can find it [here](https://github.com/lukso-network/lukso-chain-spec/blob/l14/spec.json).
 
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

`
BOOT_NODE=enode://5b0405981c0e7bb7da948f09193bc284ced90237706f28891cba10337bd7e8c55d3d16074bc3daa0b5853a273544845d906131da799ef714a372d6871c8c1305@35.242.184.135:30303`

`parity --chain spec.json --bootnodes BOOT_NODE`

where spec.json has to be retrieved from the l14 branch of the lukso-chain-spec repository. You can find it [here](https://github.com/lukso-network/lukso-chain-spec/blob/l14/spec.json).
 
## Installing the node

Install a parity node `> 2.2.7-stable` as [described here](https://wiki.parity.io/Setup).

LUKSO L14 test-network requires most of [Constantinople transitions](https://blog.ethereum.org/2019/02/22/ethereum-constantinople-st-petersburg-upgrade-announcement/), this means you need to at least run parity > 2.2.7-stable.

## Running the node

Run your parity node and connect to the LUKSO L14 test network using:
 
```bash
$ parity --chain spec.json --bootnodes enode://5b0405981c0e7bb7da948f09193bc284ced90237706f28891cba10337bd7e8c55d3d16074bc3daa0b5853a273544845d906131da799ef714a372d6871c8c1305@35.242.184.135:30303
```

The [spec.json](https://github.com/lukso-network/lukso-chain-spec/blob/l14/spec.json) is in [l14](https://github.com/lukso-network/lukso-chain-spec/tree/l14) branch of the `lukso-chain-spec` repository.

Should the above boot-node not work, you can find the current boot-node [here](https://github.com/lukso-network/lukso-chain-spec/blob/l14/bootnodes.txt).
 
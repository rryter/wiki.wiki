## Installing the node

Install a parity node `> 2.2.7-stable` as [described here](https://openethereum.github.io//Setup.html).

LUKSO L14 test-network requires most of [Constantinople transitions](https://blog.ethereum.org/2019/02/22/ethereum-constantinople-st-petersburg-upgrade-announcement/), this means you need to at least run parity > 2.2.7-stable.

## Running the node

Run your parity node and connect to the LUKSO L14 test network using:
 
```bash
$ parity --chain spec.json --bootnodes enode://6a6b0b286e3f96dee993d995f3fd435a065388664e211f02533e28c9ddc31089eb90f71d1386c3c74ee60f79df86cacdb10992c38e2f9cccac4881cb84526415@35.195.116.26:30303
```

The [spec.json](https://github.com/lukso-network/lukso-chain-spec/blob/l14/spec.json) is in [l14](https://github.com/lukso-network/lukso-chain-spec/tree/l14) branch of the `lukso-chain-spec` repository.

Should the above boot-node not work, you can find the current boot-node [here](https://github.com/lukso-network/lukso-chain-spec/blob/l14/bootnodes.txt).
 
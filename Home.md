# Welcome to the LUKSO wiki!

The following pages give you information about how to get started with the LUKSO Blockchain.

## L14 test-network

We have currently our L14 [test-network running](http://explorer.l14.lukso.network), that you can connect to, run a node and build upon. L14 is up-to-date with the latest Ethereum forks until Constantinople.

Network ID: 22 (0x16)

Enabled EiPs are:
- [eip140](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-140.md)
- [eip145](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-145.md)
- [eip211](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-211.md)
- [eip214](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-214.md)
- [eip658](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-658.md)
- [eip1014](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-1014.md)
- [eip1052](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-1052.md)
- [eip1283](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-1283.md)

Not included compared to Ethereum mainnet:
- [eip1234](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-1234.md) (Difficulty bomb adjustment)


### Building on the "L14" testnet

To build on L14 you can [run a node on your own](https://github.com/lukso-network/wiki/wiki/How-to-run-a-L14-testnet-node), or connect to our RPC endoint directly: http://rpc.l14.lukso.network:8545.

If you want to simply play around, you can follow [the building on LUKSO guide](https://github.com/lukso-network/wiki/wiki/Building-on-LUKSO).

Don't forget to get LYX in the [L14 faucet](http://faucet.l14.lukso.network).

Links:

- [Building on LUKSO](https://github.com/lukso-network/wiki/wiki/Building-on-LUKSO)
- [How to run the L14 testnet](https://github.com/lukso-network/wiki/wiki/How-to-run-a-L14-testnet-node)

- [Testnet Blockexplorer](https://blockscout.com/lukso/l14)
- [Testnet Faucet](http://faucet.l14.lukso.network)

- [Solidity Documentation](https://solidity.readthedocs.io/en/latest/)
- [Solidty Tutorials](https://ethereumbuilders.gitbooks.io/guide/content/en/solidity_tutorials.html)
- [Web3.js Documentation](https://web3js.readthedocs.io/en/1.0/)

### L14 Validator Apps

The following apps require [MetaMask](https://chrome.google.com/webstore/detail/metamask/nkbihfbeogaeaoehlefnkodbefgpgknn), or [Nifty wallet](https://chrome.google.com/webstore/detail/nifty-wallet/jbdaocneiiinmjbjlgalhcelgbejmnid) and connect to [http://rpc.l14.lukso.network:8545](http://rpc.l14.lukso.network:8545):
- [Testnet Validators](http://validators.l14.lukso.network)
- [Testnet Voting App](http://voting.l14.lukso.network)


### Further Documentaton

- [Solidity Documentation](https://solidity.readthedocs.io/en/latest/)
- [Solidty Tutorials](https://ethereumbuilders.gitbooks.io/guide/content/en/solidity_tutorials.html)
- [Web3.js Documentation](https://web3js.readthedocs.io/en/1.0/)
- [Ethereum Glossary](https://github.com/ethereum/wiki/wiki/Glossary)


## Contribute

If you are a project that wants to build on LUKSO, or want to contribute to its development, feel free to join our [discord community](https://discord.gg/E2rJPP4) and get in touch with us!

### LIPs and LRCs

We created the [LIPS repository](https://github.com/lukso-network/LIPs), which is following the guidelines of Ethereum's [EIP repository](https://github.com/ethereum/EIPs), but is specifically for smart contract standards and improvement proposals that are relevant to the LUKSO space.

If you want to start a standard discussion, please create an issue in the LIPs repository, using the format suggest [here](https://github.com/lukso-network/LIPs/blob/master/lip-X.md). When the proposal has enough support please create a pull request against the repository, to add your `eip-xxx.md` to the `LIPs` folder.

LRC's, or LIP's should initially be in draft status, when added to the `LIPs` folder, and can later be improved using pull requests to the respective eip file.

### Become a L14 validator

We are currently not adding additional validators, but might open that up in the future again.

## HBBFT development

The following pages explain how we integrate Honey Badger BFT into EVM clients like OpenEthereum/Parity.

- [Integrating Honey Badger BFT into Ethereum Clients](https://github.com/lukso-network/wiki/wiki/Integrating-Honey-Badger-BFT-into-Ethereum-Clients)
- [Integrating Honey Badger BFT into OpenEthereum Parity](https://github.com/lukso-network/wiki/wiki/Integrating-Honey-Badger-BFT-into-OpenEthereum-Parity)

### Contribute to the main net consensus algorithm

You can help us get LUKSO of the ground, by contributing to the [Honey Badger BFT (HBBFT) consensus development](https://github.com/poanetwork/hbbft), that we are developing together with [POA.network](https://github.com/poanetwork). Feel free to [pick an issue](https://github.com/poanetwork/hbbft/issues) and join our [discord community](https://discord.gg/E2rJPP4).
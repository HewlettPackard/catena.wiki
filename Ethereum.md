# Node types

* **Boot nodes** (sometimes also called **bootstrap nodes**) - Nodes that are (ideally) permanently up. New nodes connect to these first (they can be specified through command line + there is a hardcoded set for the public network) to find peers
* **Transaction nodes** - Don't mine, they just forward transactions. Could be useful for increasing throughput but we'd need to do some performance testing first
* **Light nodes** - Don't hold a complete copy of the blockchain. Usually used as backend for apps/wallets
* **Miners** - Mine transactions into blocks


# Peer discovery mechanism

https://ethereum.stackexchange.com/questions/7743/what-are-the-peer-discovery-mechanisms-involved-in-ethereum

```
NETWORKING OPTIONS:
  --bootnodes value     Comma separated enode URLs for P2P discovery bootstrap
  --nodiscover          Disables the peer discovery mechanism (manual peer addition)
  --v5disc              Enables the experimental RLPx V5 (Topic Discovery) mechanism
  --nodekey value       P2P node key file
  --nodekeyhex value    P2P node key as hex (for testing)
```

Bootnodes are hardcoded (but can be specified via command line as well): https://github.com/ethereum/go-ethereum/blob/master/params/bootnodes.go

More high-level infos: http://ethdocs.org/en/latest/network/connecting-to-the-network.html

## Static nodes

geth has a feature for supplying a pre-defined list of _static nodes_ to which the client always (re-)connects. This could be an alternative to the discovery mechanism.

http://ethdocs.org/en/latest/network/connecting-to-the-network.html#static-nodes-trusted-nodes-and-boot-nodes

## Trusted nodes

Same as static nodes but are allowed to connect even when above configured peer count.

https://ethereum.stackexchange.com/questions/2478/what-is-the-difference-between-a-static-node-and-a-trusted-node

## Our options

We have three options:

1. Nominate one (or more ... or all) nodes as bootnodes and specify those bootnodes during the startup of a new client
2. Nominate one (or more ... or all) nodes as static nodes that other peers automatically connect to
3. Connect "manually" to other nodes using the javascript console (can be scripted in ansible)

* https://ethereum.stackexchange.com/questions/2708/peer-discovery-not-working-on-private-network
* https://ethereum.stackexchange.com/questions/8712/automatic-peer-discovery-in-a-private-blockchain

# Interesting node configuration options

There is the possibility of creating **light** (doesn't hold the full blockchain) and **fast** (syncs faster because it doesn't validate the whole blockchain) nodes:

```
--fast                            Enable fast syncing through state downloads
--light                           Enable light client mode
```

https://github.com/CatalystCode/ibera-ethereum-consortium-blockchain-network describes **transaction nodes** as follows:

> Nodes are divided into mining and transaction nodes (non-mining nodes). Transaction nodes maintain a copy of the distributed ledger, but are used to submit or look up transactions from the network. Applications interact with these nodes using Ethereum’s web3 JavaScript object to execute and store important transactions within their application. A wallet is usually backed by a transaction node on the public network. Mining nodes process and commit transactions to the underlying distributed database (i.e. ledger) through a consensus process.

# Exporting & importing the blockchain

> If you already have a full Ethereum node synced, you can export the blockchain data from the fully synced node and import it into your new node.

http://ethdocs.org/en/latest/network/connecting-to-the-network.html#exporting-importing-the-blockchain

# Tools to integrate into Catena

* http://remix.ethereum.org - Web based IDE
* https://github.com/cubedro/eth-netstats - Stats about the network (Live version: https://ethstats.net/)
* http://truffleframework.com/ - Deployment tooling
* https://github.com/ethereum/mist - DApp browser. This should be installed by the clients but maybe we can provide a preconfigured version or at least documentation on how to connect
* https://parity.io/ - Alternative to Mist
* Sample apps/smart contracts

# Random ideas

* Can we automatically build and provide a REST api for smart contracts?
* How do we envision the hosting of DApps? Should we provide an nginx or apache?
### Why do we need a cluster system ?


Ethereum system's consensus algorithm is too slow. Quorum is much better but cannot satisfy some enterprise's use case.

### What is a cluster system?

In this new system, account keystores will be stored on the blockchain in the CoreKeyStore contract. Each account will also be connected to a cluster. The clusters will also have a keystore that is stored locally on the node and this cluster keystore is used to encode all user account keystores before they get pushed to the blockchain. User account keystores also need to be unencrypted to by the cluster keystore to unlock the accounts.

### Example of using our cluster system.

For example, there are two clusters: Google cluster and Facebook Cluster. Alice has an account belong to Google's cluster.

#### How to create an account?

Initially, the account must be created by any nodes belonging to the Google's cluster. When a node created it, a keyjson correspond to that account will be stored on the blockchian by using a CoreKeyStore contract(Keys[cluster][account]=keyjson).  You may wonder why we need a keyjson for one account instead of the old way of using keystore like ethereum. I will explain that later when we talk about doing transaction. 

#### How to connect a node and a cluster?
There is also another problem: how do we identify a node belonging to a cluster? First let me explain about cluster. Each cluster will have a key pair: a public key used to encrypt the data and then store on the blockchain, a private key used to decrypt the data on the blockchain. This means every account or node within this cluster will have access to this same private key and public key. For a node to join a cluster, that node have to have this cluster's unique private key and public key. For now we only consider the situation that one cluster can have multiply nodes but one node can only belonging to one cluster.

#### How to make a transaction?
What if Alice want to send a transaction to Bob? In ethereum way, Alice need first use her local keystore file (may have the risk of losing it if you lose your disk) to unlock her account, and then send the transaction. In our system, it's essentially the same way, but instead of directly using a local keystore, we ask for Alice to set a password in the first time. Whenever Alice want to unlock her account, she need to provide the correct password she set before, and then the correct password combining the keyjson she stored on the CoreKeyStore contract will return the keystore. Then Alice can do all the transaction stuff.
![](https://github.com/StentorTechnology/stentor-blockchain/wiki/Cluster-System.png)
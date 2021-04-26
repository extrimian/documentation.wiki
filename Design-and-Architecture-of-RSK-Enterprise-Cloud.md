1. [RSK Enterprise Cloud Architecture](#RSK-Enterprise-Cloud-Architecture)
1. [Architectural Goals](#Architectural-Goals)
1. [RSK Enterprise Cloud Architecture Overview](#RSK-Enterprise-Cloud-Architecture-Overview)
1. [Technologies used in RSK Enterprise Cloud](#Technologies-used-in-RSK-Enterprise-Cloud)
1. [Vault](#Vault)
1. [Diagram](#diagram)


See [here](https://extrimian.com/) for the general features RSK Enterprise Cloud has to offer.


## RSK Enterprise Cloud Architecture

This is intended to outline and convey a blockchain platform's architecture and design, allowing easy adoption with actual business applications. The autonomous and distinctive approach to blockchain implementation is often at odds with the actual need for enterprise information protection and power. This aims to shed light on the progress of the application of listed architectural blockchain elements and provides examples.

## Architectural Goals
1. Ease of integrating the Enterprise IT with a decentralized network.
1. Ease of acceleration  and development of shared business applications
1. Ease of fast-tracking business value using powerful pre-integrated solutions and services from our unrivalled ecosystem.
1. Providing a means to implement Govern Consortium Blockchains easily and hassle-free
1. Provide protection of business data by default
1. Allow business-focused control of processes
1. Connect business enterprise to decentralized networks
1. Multi-cloud (Public and Private).
1. RSK solutions and protocols.
1. Consortium Life Cycle.


## RSK Enterprise Cloud Architecture Overview

RSK Enterprise is implemented using a modular architecture meant to be run as a series of pods in Kubernetes. Every chain in RSKEC requires a running instance of the following:

Users of RSKEC are prompted to log in with Microsoft and sign up which is implemented using _Genova_. This platform provides a means for a user 
* To connect to public and private nodes
* Get URL or API key connection  etc
* View usage/consumption statistics or metrics

Using RSKEC you can directly create locations(which are supported by AKS clusters), create workspaces and environment that allows you to build and evaluate networks in diverse settings before placing them in a productive state and networks that enable you to connect to different nodes.
  

## Technologies used in RSK Enterprise Cloud

* [Lacchain Besu](https://www.lacchain.net/)
* [Besu](https://www.hyperledger.org/use/besu)
* [RSK](https://www.rsk.co/)
* [Ethereum (high manual)](https://ethereum.org/en/)

## Vault

We have a built-in system that secures, store and tightly control access to tokens, passwords, certificates, encryption keys for protecting secrets and other sensitive data. We manage the accounts of the different networks and then pass them to the client. For meta transactions we use: 
   * Testnet: A Testnet (Test Network) is an experimental network where developers can test, create, or modify functionalities and monitor the blockchain network performance.
   * Mainnets: A mainnet (Main Network) is the final, most stable, and fully functional version of the blockchain.

## Diagram

RSK Enterprise Cloud current implementation plan of our infrastructure :

![](https://github.com/extrimian/documentation/blob/main/images/RSKEC%20-%20SaaS%20(7).png)











## Reference
_* **locations**: this is the home region where the Genova AKS cluster is deployed. EJ Azure: West US 2, Azure: France Central, AWS: us-east-2, AWS: eu-central-1. it lists the available ones or the option to request a special one, at another cost....),_
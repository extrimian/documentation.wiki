See [here](https://extrimian.com/) for the general features RSK Enterprise Cloud has to offer.


## RSK Enterprise Cloud Architecture

This is intended to outline and convey a blockchain platform's architecture and design, allowing easy adoption with actual business applications. The autonomous and distinctive approach to blockchain implementation is often at odds with the actual need for enterprise information protection and power. This aims to shed light on the progress of the application of listed architectural blockchain elements and provides examples.

## ARCHITECTURAL GOALS
1. Ease of integration of existing systems
2. Ease of development for traditional engineers and coders unfamiliar with
blockchain, distributed systems, and cryptography
3. Client server style and simple RESTful integration points for business integration
4. Simple architecture (exible and usable for unforeseen applications)
4/18/2019 Dragonchain | Dragonchain Architecture
https://dragonchain.github.io/architecture 3/20
5. Provide protection of business data by default
6. Allow business focused control of processes
7. Fixed length period blocks
8. Short/fast blocks
9. Currency agnostic blockchain (multi-currency support)
10. No base currency
11. Interoperability with other blockchains public and private
12. Adoption of standards as they become available see W3C Blockchain Community
Group blockchain standardization
(https://github.com/w3c/blockchain/blob/master/standards.md) and Disney
Blockchain Standardization Notes (https://dragonchain.github.io/blockchainstandardization)

## RSK Enterprise Cloud Architecture Overview

RSK Enterprise is implemented using a modular architecture meant to be run as a series of pods in Kubernetes. Every chain in RSKEC requires a running instance of the following:

Users of RSKEC are prompted to log in with Microsoft and sign up which is implemented using _Genova_. This platform provides a means for a user 
* To connect to public and private nodes
* Get url/apikey/connection data etc
* View usage/consumption statistics/metrics

Using RSKEC you can directly create workspaces, choose locations (this is the home region where the Genoa AKS cluster is deployed. EJ Azure: West US 2, Azure: France Central, AWS: us-east-2, AWS: eu-central-1. it lists the available ones or the option to request a special one, to another cost....), create an environment that allows you to build and evaluate networks in diverse settings before placing them in a productive state and networks that enable you to connect to nodes.
  

## Technologies used in RSK Enterprise Cloud

   Besu, Lacchian Besu,RSK, Ethereum (high manual)

## Vault: 

We have a built-in system that secures, store and tightly control access to tokens, passwords, certificates, encryption keys for protecting secrets and other sensitive data. We manage the accounts of the different networks and then pass them to the client? Meta transactions
   * Tesnet
   * Mainnets 


## Diagram

RSK Enterprise Cloud current implementation plan of our infrastructure :

![](https://github.com/extrimian/documentation/blob/main/images/RSKEC%20-%20SaaS%20(7).png)



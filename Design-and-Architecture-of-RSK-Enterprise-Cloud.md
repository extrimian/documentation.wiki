See the general RSK Enterprise Cloud architecture/design [here](https://extrimian.com/).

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



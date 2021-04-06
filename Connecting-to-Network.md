
1. [How to setup connection to a network](#how-to-set-up-connection-to-a-network)

1. [End to End Example](#end-to-end-example)

1. [How to set connection through private key](#how-to-set-connection-through-private-key)

With the RSKEC platform, you can connect to:
* Private or Individuals or Permissioned networks

* Public or Shared or Permissionless networks

* Consortium networks

## How to setup connection to a network

To set up a connection to a network with the RSKEC platform you need to:

1. First go through the process of creating a [Location](https://github.com/extrimian/documentation/wiki/Location), [Workspace](https://github.com/extrimian/documentation/wiki/Workspace), [Environment ](https://github.com/extrimian/documentation/wiki/Environment).

1. Next, follow the steps [here](https://github.com/extrimian/documentation/wiki/Network) to create your network.

1. Once your network is created we can view the details from your environment dashboard; by navigating to the environment you created the network for. 

    ![](https://github.com/extrimian/documentation/blob/main/images/checkenv.png)

1. Clicking on the network you can now view your network details.

    ![](https://github.com/extrimian/documentation/blob/main/images/NetworkDetail.png)

1. From your network details you can view the information you need to make a connection; **endpoint, authentication and value**.

## End to end example

Here is a workflow example on how to test your connection with Metamask. 

1. Once you have Metamask downloaded, click on network and select **Custom RPC**

    ![](https://github.com/extrimian/documentation/blob/main/images/customrpc.png)

1.  FIll in the fields, first giving the network a name.

     ![](https://github.com/extrimian/documentation/blob/main/images/rpcmetamask.png)

1. For your RPC URL: copy the endpoint, the authentication and the value which are the URL parameters from your Network details. it should be look like this:

     `http://52.188.3.201/route/60662489b2e333002b314a58?apikey=shfbfjjkerklw2mnkwll`

1. For the chain ID using Besu network is 2018. Currently, RSKEC supports only BESU network. 

1. **Note**: You can input any chain ID number and the platform brings up the current id that matches the network.

1. Click on save.

## How to set connection through private key

Some platforms have the option to import an account which you can do via a private key or a JSON file. 

Currently, RSKEC supports using a private key to import your account and set up a connection to a network.

Using Metamask for instance you can import your account by:
1. Clicking on your account profile

   ![](https://github.com/extrimian/documentation/blob/main/images/importaccount.png)

1. Select **import account** option

1. Select private key

    ![](https://github.com/extrimian/documentation/blob/main/images/newkey.png)

1. On your network details: on your Prefunded account 1 make the private key visible by clicking on the toggle button.

    ![](https://github.com/extrimian/documentation/blob/main/images/privatekey.png)

1. Copy and paste your private key in Metamask then click on the import

1. Your account will be imported immediately 

1. You can view your imported account by clicking on your account profile
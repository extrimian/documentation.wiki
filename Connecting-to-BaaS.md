
1. [What are services?](what-are-services)

1. [Creating services in RSKEC](creating-services-in-rskec)

To make use of RSKEC in its full functionality we would be creating a service through the **Blockchain as a service(BaaS)** option.


## What are services?

Services are nodes in public networks. They also act as an access point to such nodes. Once we've built a service, we can be able to send transactions and communicate or interact with these public networks e.g Lacchain, RSK, and so on.

RSKEC offers this option to enable users to add services and manage their Blockchain applications. 

In the workflow below we provide a step-to-step guide on how to create a service and connect a blockchain network with that service


## Creating service in RSKEC 

To create a service in RSKEC first, you need to:

1.  First activate your account, if not the functionality won’t work.
1. Then set up your [location](https://github.com/extrimian/documentation/wiki/Location) and [Workspace](https://github.com/extrimian/documentation/wiki/Workspace). 
1. On your workspace dashboard, click on the workspace you want to add the service for. It reveals your workspace details.
1. On the BaaS(Blockchain-as-a-Service) click on the `+` to add a new service.

   ![](https://github.com/extrimian/documentation/blob/main/images/baas.png)

1. There are options to select from: to connect to a private node or a public node. 

1. Then choose between API or JWT. You can make a choice according to your needs.

    ![](https://github.com/extrimian/documentation/blob/main/images/newservice.png)

1. Once you have selected the service that you want click on **create**

1. Once your service is created it will be added below under BaaS.

    ![](https://github.com/extrimian/documentation/blob/main/images/added.png)

1. Clicking on the service added below shows you the: **Endpoint, type of authentication you chose and Value**.

1. For **API**, it looks like this:

    ![](https://github.com/extrimian/documentation/blob/main/images/ServiceDetail.png)


     With this information `[endpoint]?apikey=[value]`, you can connect and send a transaction to a blockchain network. 


1. For **JWT**, it looks like this:

     ![](https://github.com/extrimian/documentation/blob/main/images/MicrosoftTeams-image%20(4).png)

     With this information `[endpoint]?jwt=[value]`, you can connect and send a transaction to a blockchain network. 

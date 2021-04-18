
1. [Downloading RSK Enterprise Cloud](#downloading-rsk-enterprise-cloud)
1. [Setting up your account](#setting-up-your-account)


To start making full use of the RSK Enterprise Cloud you will need to download It from Azure Marketplace, log in with your email and password and activate your account by putting in your token which you get after downloading the RSK Enterprise Cloud.

By Setting up and activating your account, you will be able to create and connect to services later.

##  Downloading RSK Enterprise Cloud

1. The first step to downloading RSKEC is to sign in to your Azure account. 

1. You may sign up directly through [portal.azure.com](https://portal.azure.com/#home) to your Microsoft Azure account with the different sign-in options available or create an account if you don’t have one. 


    ![](https://github.com/extrimian/documentation/blob/main/images/signin.png)


1. To be able to access services on Azure you need to subscribe to Azure, if you do not have an active subscription then you need to select a subscription method. On the home page, there are different subscription options to select from according to your need.
 
     ![](https://github.com/extrimian/documentation/blob/main/images/azuresub.png)

1. To learn more on the prerequisites for owning an Azure account you can check [here](https://docs.microsoft.com/en-us/learn/modules/create-an-azure-account/)

1.   On Azure Services click on **Marketplace** and search for **RSK Enterprise Cloud(preview)**.

       ![](https://github.com/extrimian/documentation/blob/main/images/azure.png)

1.  On the RSK Enterprise Cloud(preview), select a plan you want and click on **Set up and Subscribe**.

       ![](https://github.com/extrimian/documentation/blob/main/images/MicrosoftTeams-image.png)

1.  Under the Basics tab, you should see your **Plan details**. Fill in the fields by selecting the type of Subscription you want.

1. In your **Resource Group**, select an existing resource group according to your needs or create one.

1.  Your **Resource Group Location** changes based on the Resource Group you select.

1.  Input your name and click on **Review and Subscribe**.

     ![](https://github.com/extrimian/documentation/blob/main/images/MicrosoftTeams-image3.png)

1. Review the terms of use and the information you provided, then click on the checkbox and proceed to **Subscribe**. It takes some seconds to complete your purchase

     ![](https://github.com/extrimian/documentation/blob/main/images/MicrosoftTeams-image5.png)



## Setting up your account

At this point, you have completed your purchase of the RSK Enterprise Cloud subscription on the Azure Marketplace. 

Once your subscription is complete you can now configure your account by clicking on the **Configure account now**.

   ![](https://github.com/extrimian/documentation/blob/main/images/MicrosoftTeams-image6.png)

You will get redirected to the RSK Enterprise Cloud landing page where you sign in with your Microsoft account

 ![](https://github.com/extrimian/documentation/raw/main/images/newrsk.png)

After the sign-in is complete, you will be given a form to fill to finish the linking process of your RSK Enterprise Cloud with your Azure subscription.

On the form complete the following fields: **Name, company, Email, Phone Number, Country, Region, Additional Info.**

Once the fields are properly filled click on **Submit**.

![](https://github.com/extrimian/documentation/blob/main/images/m8.png)

Once you submit, you will get a link to download the platform installer and the activation code.
![](https://github.com/extrimian/documentation/blob/main/images/m9.png)

Download and execute the install package in the target Virtual Machine on your Azure Tenant. Follow the readme install instructions to install rskec-installer-tar.gz.

* Unzip the package: tar zxvf rskec.tar.gz
* Go to the installer directory: cd rskec-installer
* Open the README.md file.
Access the newly installed RSK Enterprise Cloud instance using the Virtual Machine Public IP address or with the DNS name.

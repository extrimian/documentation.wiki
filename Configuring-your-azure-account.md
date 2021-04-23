1. [Client ID and Tenant ID](#client-id-and-tenant-id)
1. [Secret ID](#secret-id)
1. [Subscription ID](#subscription-id)


The next step after downloading and setting up your RSKEC account is to configure your account to get your Azure Data which is used when creating [locations](https://github.com/extrimian/documentation/wiki/Location) in RSKEC.

   ![](https://github.com/extrimian/documentation/blob/main/images/IDS.png)

* **Client ID**: Client ID is the ID of the specific application you have created in Azure Active Directory, you will likely have many applications for different purposes.
* **Tenant ID**: Tenant ID identifies which Azure instance the application sits under, so Azure knows where to look when you request things using that client ID.
* **Secret ID**: Secrets are any sequence of bytes under 10 KB like connection strings, account keys, or the passwords for private key files.
* **Subscription ID**: Subscription ID uniquely identifies the subscription to use for your Azure services.

> Note: **Client ID AKS** and **Client AKS secret** are used for creating your AKS(Azure Kubernetes Services) cluster in azure. This is done to provide an extra layer of security and configuration when using azure. The value for Client ID AKS and Secret ID AKS are the same as the Client ID and Secret ID i.e the values remain the same. You can check [here](https://docs.microsoft.com/en-us/azure/active-directory/develop/howto-create-service-principal-portal) to read more on how and why this is used.

![](https://github.com/extrimian/documentation/blob/main/images/AKSMT.png)


## Client ID and Tenant ID


1. You will need to sign up directly through [portal.azure.com](https://portal.azure.com/#home) to your Microsoft Azure account with the different sign-in options available or create an account if you don’t have one.

    ![](https://github.com/extrimian/documentation/blob/main/images/signin.png)

1. Once you are signed in, on the search bar, search for App registrations

   ![](https://github.com/extrimian/documentation/blob/main/images/Appreg.png)

1. Next, Click `+ New Registration` 

     ![](https://github.com/extrimian/documentation/blob/main/images/Appnewreg.png)

1. Enter your app Name and select **Accounts in any organizational directory (Any Azure AD directory - Multitenant)**

1. Click on Register.

    ![](https://github.com/extrimian/documentation/blob/main/images/Appregister.png)

1. Once that is done your app is now registered and you can view your **CLIENT ID** and **TENANT ID**. 
 
      ![](https://github.com/extrimian/documentation/blob/main/images/Appview.png)

1. Copy your **Application (Client) ID**  and **Directory (Tenant) ID** and store it in a place you will remember. 
 
## Secret ID

1. On the search bar, go to your App registrations, to view the different apps you have created and click on the one you want to create a Secret ID for.
 
   ![](https://github.com/extrimian/documentation/blob/main/images/SecretOwned.png)
 
1. On the left, Go to **Certificate & Secrets**

   ![](https://github.com/extrimian/documentation/blob/main/images/SecretCert.png)
 
1. In the Client Secrets section, click on `+ Client Secret`

    ![](https://github.com/extrimian/documentation/blob/main/images/Secretclient.png)
 
1. Enter the description for your secret id and set the expiration time according to your need.
 
1. Click on **Add**
  
    ![](https://github.com/extrimian/documentation/blob/main/images/Secretadd.png)

1. Your Secret ID is now created. Copy the secret value which is your **SECRET ID** and store it in a place you can remember.

      ![](https://github.com/extrimian/documentation/blob/main/images/SecretC.png)

   > **Note**: (after a couple of minutes the value will be hidden and will not be accessible anymore if lost a new secret must be created)
 
 
## Subscription ID
 
1. On the search bar, go to Subscriptions

1. Click on your desired subscription. 
 
    ![](https://github.com/extrimian/documentation/blob/main/images/MT.png)

1. Next copy your **Subscription ID**

   > **Note:** if you do not have any active subscription click on `+ Add`. It redirects you to a page where you can select a subscription method according to your need. 

    ![](https://github.com/extrimian/documentation/blob/main/images/Subscriptionadd.png)


 
1. To add role assignment, go to Access Control (IAM)
 
     ![](https://github.com/extrimian/documentation/blob/main/images/MTsimage1.png)

1. Click `+Add` and on the upper menu **Add Role Assignment**.

     ![](https://github.com/extrimian/documentation/blob/main/images/MTsrole.png)


1. Next, set Role as Contributor and set assign assess to either user, group or service principal

     
1. Then, Search the app name created previously
 
1. Finally click on **Save**.


      ![](https://github.com/extrimian/documentation/blob/main/images/MTs.png)

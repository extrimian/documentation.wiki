
1. [Configuring your account](#)

The next step after downloading and setting up your RSKEC account is to configure your account to get your 

* Client ID
* Tenant ID
* Secret ID
* Subscription ID


Create Azure Account
 
Go to Azure Active Directory (searchbar)
 
Go to App Registrations (left menu) 
 
Select + New Registration (upper menu)
Enter App Name
Select Accounts in any organizational directory (Any Azure AD directory - Multitenant)
Select Register (button)
 
Copy Application (Client) ID -> CLIENT ID
Copy Directory (Tenant) ID -> TENANT ID
 
Open the recently created App
 
Go to Certificate & Secrets (left menu)
 
In the Client Secrets section, select + Client Secret
 
Enter Description
Set expiration time as required
 
Select Add (button) 
 
Copy the secret value -> SECRET ID
(after a couple minutes the value will be hidden and will not be accessible anymore, if lost a new secret must be created)
 
Repeat App registration process a second time (this will be the AKS version)
 
Go to Subscriptions (serachbar)
 
Open the desired subscription 
 
Copy Subscription ID -> SUBSCRIPTION ID
 
Go to Access Control (IAM)
 
Select +Add and then Add Role Assigment (upper menu)
 
Set Role = Contributor
Set Assign Access to = User, group, or service principal 
 
Set Select = Search the app name created previously
 
Select Save (button)

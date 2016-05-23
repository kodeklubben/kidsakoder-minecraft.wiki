# Azure
> **WARNING:** If you're not using a free trial account, then you will be charged for using Azure resources.

In order to deploy this project, you need to have an active Azure subscription.

TODO: Add more details on free trial

## Setup credentials and certificates

### Step 1: Download the Azure publish settings file
> **WARNING:** The Azure publish settings file contains credentials to administer your Azure subscription and services. Please make sure you store it safely.

In order to use Terraform with Azure, Terraform needs a credential file called **publish settings** file from Azure which can be found [here](https://manage.windowsazure.com/publishsettings).

Rename the file to `secret.publishsettings` and place it in the [/terraform/](../../blob/master/terraform/) directory.
`


### Step 2: Create Azure certificates for Salt Cloud
> **WARNING:** The Azure certificates contains credentials to administer your Azure subscription and services.
Please make sure you store it safely.
If either certificates are compromised, you'll need to revoke the management certificate in the [Azure management portal](https://manage.windowsazure.com).

In order for Salt to create machines in Azure, two are certificates are needed:

A `.cer` file, which is uploaded to Azure via the "Upload a Management Certificate" action of the "Management Certificates" tab within the "Settings" section of the old [Azure management portal](https://manage.windowsazure.com).

A `.pem` file called `azure.pem` which should be placed in [/saltstack/salt/cloud/files/](../../blob/master/saltstack/salt/cloud/files/).
The `.pem` file will be distributed to the Salt Master so it can create and destroy VMs.

#### How to generate certificates
> **Windows:** In order to use the program below, you may need to use [Git Shell](https://desktop.github.com/), [Git for Windows](https://git-for-windows.github.io/), [Cmder](http://cmder.net), or one of the virtual machines created by Vagrant.

Generate the .pem file.
```
openssl req -x509 -nodes -days 1068 -newkey rsa:4096 -keyout azure.pem -out azure.pem
```

Generate .cer certificate from .pem file.
```
openssl x509 -inform pem -in azure.pem -outform der -out azure.cer
```


### Step 3: Add Azure information to Salt Cloud pillar
In order for Salt to create machines in Azure, we need to specify which Azure subscription and infrastructure we will be using.

Open [/saltstack/pillar/cloud.sls](../../blob/master/saltstack/pillar/cloud.sls) and fill out the following items:

#### `subscription_id`
You can find the **Subscription ID** in the [Subscriptions page in the Azure Portal](https://portal.azure.com/#blade/Microsoft_Azure_Billing/SubscriptionsBlade), or you can open the **Publish Settings** file from step 1.

#### `media_link`
The **Media Link** is the URL of the storage container in Azure that will store the VMs.

The form generally looks like this, and you can find the name of the storage service in the the Terraform definition in [/terraform/site/variables.tf](../../blob/master/terraform/site/variables.tf).
```
http://nameofstorageservice.blob.core.windows.net/vhds
```

Alternatively, you can find the URL directly in the [Azure Portal](https://portal.azure.com/), by clicking on the `storage service`, and then on the `Blob service` if you've already created it.


### Step 4: Create SSH keys for Azure
> **WARNING:** The SSH keys

TODO: Add info about SSH

#### How to generate SSH keys
> **Windows:** In order to use the program below, you may need to use [Git Shell](https://desktop.github.com/), [Git for Windows](https://git-for-windows.github.io/), [Cmder](http://cmder.net), or one of the virtual machines created by Vagrant.

Create a new ssh key type RSA, 4096 bits, with the filename kidsakoder, using the provided email as a label.
```
ssh-keygen -t rsa -b 4096 -f kidsakoder -C "your_email@example.com"
```



<br />

# DNSimple
[DNSimple](https://dnsimple.com) is used to manage the domain and records for this project.

Right now it is only to create a domain record for the master server.

In order to create and edit DNS records, Terraform needs the **email** and an **API token** of a DNSimple account.
The **API token** can be found on the [user page](https://dnsimple.com/user) on DNSimple.
Use the [terraform.tfvars.example](../../blob/master/terraform/terraform.tfvars.example) as a template and fill in the email and API token in `terraform/terraform.tfvars`.  

_Please note that **Single-domain tokens** do not work as of writing._

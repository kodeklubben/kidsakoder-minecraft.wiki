# Azure 
In order to deploy this project, you need to have an active Microsoft Azure account and subscription. 

### Step 1: Sign up for a free trial (optional)
Azure provides a 30-day free trial for new customers. Sign up for the trial [here](https://azure.microsoft.com/en-us/pricing/free-trial/).


# Terraform
### Step 1: Download the Azure publish settings file
In order to manage resources in Azure, Terraform needs a credential file called **publish settings** file from Azure.

* Download it from [https://manage.windowsazure.com/publishsettings](https://manage.windowsazure.com/publishsettings).
* Rename the file to `secret.publishsettings` and place in the **[/terraform/](../blob/master/terraform/)** directory in the repository.

> **WARNING:** The Azure publish settings file is a sensitive file. Please make sure you store these safely, as they contain credentials to administer your Azure subscription and services.


### Step 2: Choose a prefix for your Azure environment
Azure requires unique names for some of the services. To make sure we have somewhat unique names, we add a prefix to the services we create with Terraform.

> **Note:** The default value is `kidsakoder`, if 
* Change the value of the `prefix_name` in **[/terraform/variables.tf](../blob/master/terraform/variables.tf)**. 
* The default value is `kidsakoder`, if you're deploying as someone else, then change it.


# Salt Cloud
### Step 1: Create Azure certificates for Salt Cloud
In order for Salt Cloud to authenticate with Azure to manage virtual machines, it needs a couple of certificates.

* `.cer` file, which is uploaded to Azure via the "Upload a Management Certificate" action of the "Management Certificates" tab within the "Settings" section of the old [Azure management portal](https://manage.windowsazure.com).

* `.pem` file called `azure.pem` which should be placed in **[/saltstack/salt/cloud/files/](../../blob/master/saltstack/salt/cloud/files/)**. 
The `.pem` file will be distributed to the Salt Master so it can create and destroy VMs.

> **WARNING:** Please make sure you store these safely, as they contain credentials to administer your Azure subscription and services. If either certificates are compromised, you'll need to revoke the management certificate in the [Azure management portal](https://manage.windowsazure.com).


#### How to generate certificates
> **Windows:** In order to run the commands below, you may need to use [Git Shell](https://desktop.github.com/), [Git for Windows](https://git-for-windows.github.io/), [Cmder](http://cmder.net), or one of the virtual machines created by Vagrant.

Generate the .pem file.
```
openssl req -x509 -nodes -days 1068 -newkey rsa:4096 -keyout azure.pem -out azure.pem
```

Generate .cer certificate from .pem file.
```
openssl x509 -inform pem -in azure.pem -outform der -out azure.cer
```


### Step 4: Add Azure information to Salt Cloud pillar
In order for Salt to create machines in Azure, we need to specify which Azure subscription and infrastructure we will be using.

Open **[/saltstack/pillar/cloud.sls](../../blob/master/saltstack/pillar/cloud.sls)** and fill out the following items:

* **`subscription_id`**

You can find the **Subscription ID** in the [Subscriptions page in the Azure Portal](https://portal.azure.com/#blade/Microsoft_Azure_Billing/SubscriptionsBlade), or you can open the **Publish Settings** file from step 1.

* **`media_link`**

The **Media Link** is the URL of the storage container in Azure that will store the VMs. 

The form generally looks like:
```
http://nameofstorageservice.blob.core.windows.net/vhds
```

You can find the name of the storage service by running `Terraform plan` in the **[/terraform/](../blob/master/terraform/)**.

The output should look something like this:
```
...
+ module.site.azure_storage_service.default
    account_type:  "" => "Standard_GRS"
    label:         "" => "Made by Terraform."
    location:      "" => "North Europe"
    name:          "" => "kidsakoderstorage"
    primary_key:   "" => "<computed>"
    secondary_key: "" => "<computed>"
    url:           "" => "<computed>"
...
```

Alternatively, you can find the URL directly in the [Azure Portal](https://portal.azure.com/), by clicking on the `storage service`, and then on the `Blob service` if you've already created it.


### Step 5: Setup SSH keys
In order to securely access the virtual machines we create in Azure, we'll use SSH keys for authentication.
Salt will distribute the public key to all the virtual machines we create so they can easily be accessed.

> **What is key-based authentication: **Key-based authentication uses two keys, one "public" key that anyone is allowed to see, and another "private" key that only the owner is allowed to see. To securely communicate using key-based authentication, one needs to create a key pair, securely store the private key on the computer one wants to log in from, and store the public key on the computer one wants to log in to.

#### How to generate SSH keys
> **Windows:** In order to run the commands below, you may need to use [Git Shell](https://desktop.github.com/), [Git for Windows](https://git-for-windows.github.io/), [Cmder](http://cmder.net), or one of the virtual machines created by Vagrant.

We need to generate a pair of SSH keys which consists of a `private key` file called `kidsakoder`, and a `public key` file called `kidsakoder.pub`

To create the pair of keys, run the following:
```
# ssh-keygen [-t type of key] [-b amount of bits] [-f output_keyfile] [-C comment]
ssh-keygen -t rsa -b 4096 -f kidsakoder -C "your_email@example.com"
```

#### Storing the keys
> **WARNING:** Please make sure to store the keys safely as they grant access to the machines.

##### Public key
Place the public key, `kidsakoder.pub`, in **[/saltstack/salt/common/files/](../../blob/master/saltstack/salt/common/files/)**

##### Private key
Place the private key, `kidsakoder`, in the `.ssh` directory in your home directory. If it's not there, then just create it.

> **Windows:** In Windows this is usually in the user directory, i.e. `C:\Users\John\`


#### Setting up your SSH configuration
In order for SSH to know which key to use, it is recommended that you add it to your SSH configuration.

##### Linux/OS X
Create a file called `config` in your `.ssh` directory. If it is already there, add the following lines to the end.

```
# The host uses the prefix defined in step 2 in the form of <prefix_name>-master.cloudapp.net
Host kidsakoder-master.cloudapp.net
  User kidsakoder
  IdentityFile ~/.ssh/kidsakoder
```


##### Windows
Create a file called `config` in your `.ssh` directory. If it is already there, add the following lines to the end.

```
# The host uses the prefix defined in step 2 in the form of <prefix_name>-master.cloudapp.net
Host kidsakoder-master.cloudapp.net
  User kidsakoder
  IdentityFile "C:\Users\YourUsernameHere\.ssh\kidsakoder"
```
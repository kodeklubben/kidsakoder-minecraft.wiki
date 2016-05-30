# Deploying with Terraform
We use [Terraform](https://www.terraform.io/) to create the cloud infrastructure on Microsoft Azure and then deploy the master server.
Terraform is a tool for building, and launching infrastructure from code on multiple different cloud platforms.  
Just like with Vagrant in the development environment, Terraform allows us to quickly build and tear down a consistent cloud infrastructure based on configuration files.

See the [Terraform Docs](https://www.terraform.io/docs/index.html) for more information on Terraform.

## How is the Terraform infrastructure set up?
The Terraform infrastructure is defined in the **[terraform/](../blob/master/terraform/)** directory.

The main configuration file that ties everything together is **[main.tf](../blob/master/terraform/main.tf)**.

### Terraform directory layout
<pre>
<b>terraform/</b>
├── main.tf
├── <b>master/</b>
│   ├── bootstrap.sh
│   ├── master.tf
│   ├── outputs.tf
│   └── variables.tf
├── <b>site/</b>
│   ├── network.tf
│   ├── outputs.tf
│   ├── storage.tf
│   └── variables.tf
└── variables.tf
</pre>

The two directories `site` and `master` are Terraform modules:
* The **[`site`](../blob/master/terraform/site/)** module defines the infrastructure (network, storage and security groups)
* The **[`master`](../blob/master/terraform/master/)** module defines the `master` server


### Terraform infrastructure graph
Terraform has a handy function for generating dependency graphs for the infrastructure that is defined in the configuration files. 

[![Graph for Azure infrastructure from Terraform](images/terraform_azure_graph.png)](images/terraform_azure_graph.png)

> **Note:** See [Terraform Graph](https://www.terraform.io/docs/commands/graph.html) for more information on how the graph is generated.


## Getting started with Terraform

### Step 1: Getting the Terraform modules
> **Note:** Make sure you are in the **[terraform/](../blob/master/terraform/)** directory when you are using Terraform to deploy.

If this is a clean checkout of this project, we'll need to tell Terraform to fetch the modules used in this project. 

This can be done by running the following:
```
terraform get
```

This should result in something like the snippet below. The paths depend on the location of the project.
```
Get: file://C:/dev/kidsakoder-minecraft/terraform/site
Get: file://C:/dev/kidsakoder-minecraft/terraform/master
```


### Step 2: Planning a Terraform run
Before doing anything in Terraform, it is always useful to plan ahead to see what Terraform actually will do.
Terraform will check the current state and see what needs to be done (such as creating, modifying or destroying resources) to get to the desired state.

To see what Terraform has planned to do, run the following:
```
terraform plan
```

If this is the first time, it should list out a list of the resources Terraform will create. 

Here's a small example snippet of what you should see:
<pre>
...
<b>+ module.site.azure_security_group.private</b>
    label:    "" => "<computed>"
    location: "" => "North Europe"
    name:     "" => "private"

<b>+ module.site.azure_security_group.public</b>
    label:    "" => "<computed>"
    location: "" => "North Europe"
    name:     "" => "public"
...
<b>Plan:</b> 10 to add, 0 to change, 0 to destroy.
</pre>


### Step 3: Applying a Terraform plan
> **Note:** Terraform saves the state of the infrastructure in a `terraform.tfstate` file. This file is stored locally in the same directory where you run Terraform. Terraform only knows what is in this state file, so don't lose it. For future improvement, Terraform supports saving remote state in [remote state](https://www.terraform.io/docs/commands/remote-config.html)

> **Note:** Please note that applying a Terraform plan can take some time, especially when provisioning virtual machines.

In order to apply the plan which we just reviewed in [step 2](#step-2-planning-a-terraform-run), we just need to run the following:
```
terraform apply
```

Terraform will then try to apply the plan and list out the results.


## Working with Terraform

### Updating the infrastructure
If you wish to apply some changes to the infrastructure, you should make sure to plan first to see what Terraform will do.

```
terraform plan
```
```
terraform apply
```


### Redeploying a resource
If you wish to redeploy a resource or recreate it, you can use Terraforms `taint` command.

When you taint a resource, Terraform will destroy and recreate it the next time you run `apply`.

For example, if we wish to redeploy the `master` server, we first need to taint the resource:
```
terraform taint -module=master azure_instance.master
```

Then we can run `plan` to verify that we tainted the right resource:
```
terraform plan
```

> **Note:** If you taint the wrong resource, you can use `terraform untaint -module=master azure_instance.master`

Finally we can `apply` to apply the change:
```
terraform apply
```


### Destroying the environment
> **WARNING**: Destroying an environment is **NOT** reversible!

If you wish to destroy the whole environment you can do so by running the following:
```
terraform destroy
```
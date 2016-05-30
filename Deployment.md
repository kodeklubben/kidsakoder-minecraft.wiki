# Deploying with Terraform
We use [Terraform](https://www.terraform.io/) to create the cloud infrastructure on Microsoft Azure and then deploy the master server.
Terraform is a tool for building, and launching infrastructure from code on multiple different cloud platforms.  
Just like with Vagrant in the development environment, Terraform allows us to quickly build and tear down a consistent cloud infrastructure based on configuration files.

See the [Terraform Docs](https://www.terraform.io/docs/index.html) for more information on Terraform.

## How is the Terraform infrastructure set up?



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

In order to apply the plan which we just reviewed in [step 2](#step-2-planning-a-terraform-run), we just need to run the following:
```
terraform apply
```

Terraform will then 


## Working with Terraform

#### Changing the infrastructure
```
# See how the changes will impact the infrastructure
terraform plan

# Apply any changes
terraform apply
```

##### Redeploying a resource in a module
If one needs to redeploy a resource (such as a VM), one can use the `taint` command in Terraform.
If a resource has been tainted, Terraform will try to destroy and recreate it the next time you run `apply`.
Again, before applying any changes, it is smart to see what Terraform is planning to do by running `play` first.
Should you taint the wrong resource, you can easily revert it by using the `untaint` command.

###### Taint command format
```
# In order to redeploy a resource, you can taint it.
terraform taint -module=<module-name> <resource_type>.<resource_name>

# In case a resource has been tainted by accident, you can just untaint it.
terraform untaint -module=<module-name> <resource_type>.<resource_name>
```

###### Example scenario: redeploying the Salt master using taint
```
# Here we taint the Salt master which is an Azure instance in the master module.
terraform taint -module=master azure_instance.master

# See how the changes will impact the infrastructure
terraform plan

# Apply the changes to the infrastructure
terraform apply
```
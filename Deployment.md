## Infrastructure
| Service        | Name                      | Supported |
|----------------|---------------------------|-----------|
| Cloud platform | [Microsoft Azure](https://azure.microsoft.com/en-us/)           | Yes       |
| Cloud platform | [Amazon Web Services (AWS)](https://aws.amazon.com/) | Not yet   |

### How to deploy infrastructure with Terraform
Make sure you are in the **[/terraform/](../blob/master/terraform/)** directory when you are using Terraform to deploy.

> **Note:** Terraform saves the state of the infrastructure in a `terraform.tfstate` file. This file is stored locally in the same directory where you run Terraform. Terraform only knows what is in this state file, so don't lose it. For future improvement, Terraform supports saving remote state in [remote state](https://www.terraform.io/docs/commands/remote-config.html)

#### Getting the Terraform modules
If this is a clean checkout of this project, we'll need to tell Terraform which modules are available. This can be done by running the following:

```
terraform get
```

#### Planning a Terraform run
Before applying any changes or creating resources, it is smart to plan ahead to see what Terraform will do by running the command below.

This will display a plan of what Terraform will do.

```
terraform plan
```


#### Applying a Terraform plan to create the infrastructure
In order to apply the plan, we just need to run the following:

```
terraform apply
```


#### **TODO:** Add steps with Ansible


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
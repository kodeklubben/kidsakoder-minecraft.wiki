## Deployment
### Architecture
| Service        | Name                      | Supported |
|----------------|---------------------------|-----------|
| Cloud platform | [Microsoft Azure](https://azure.microsoft.com/en-us/)           | Yes       |
| Cloud platform | [Amazon Web Services (AWS)](https://aws.amazon.com/) | Not yet   |
| DNS provider   | [DNSimple](https://dnsimple.com/)                  | Yes       |


### Requirements
#### Terraform
First make sure `Terraform` is installed:

Terraform uses SSH to provision the initial virtual machines when deploying.
As of right now, it only supports authentication with username and password.
Use the [terraform.tfvars.example](terraform/terraform.tfvars.example) as a template and fill in the SSH settings in `terraform/terraform.tfvars`.  

#### Azure

### How to deploy with Terraform
Make sure you are in the [terraform](terraform/) directory when you are using Terraform to deploy.

#### Initial deployment
```
# Get the Terraform modules used in this directory
# NOTE: Only needed when running for the first time or changes have been made to the modules
terraform get

# Generate an execution plan of what Terraform plans to deploy
terraform plan

# Build the infrastructure
terraform apply
```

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
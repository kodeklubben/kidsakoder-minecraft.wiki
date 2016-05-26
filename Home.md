# Project information

## Stack
* **[Flask](http://flask.pocoo.org/):** Web framework
* **[Celery](http://www.celeryproject.org/):** Python task queue/scheduler
* **[Salt](https://docs.saltstack.com/en/latest/):** Configuration management
* **[Vagrant](https://www.vagrantup.com/):** Development environment
* **[Terraform](https://www.terraform.io/):** Cloud orchestration
* **[Ansible](http://docs.ansible.com/):** Configuration deployment


#### Configuration management
[Salt](http://saltstack.com/community/) from [SaltStack](http://saltstack.com/) is the configuration management tool used in this project.
See the [Salt Docs](https://docs.saltstack.com/en/latest/) for more documentation.

#### Development environment
In order to ease the development and testing of this project, a tool called [Vagrant](https://www.vagrantup.com/) is used.
Vagrant allows for easily creating defined local development environments with virtual machines using [Virtualbox](https://www.virtualbox.org/) or other providers.
The aim is to define an environment that looks like the production environment (such as the cloud) that is the same for everyone so developers can quickly test changes without impacting the production environment.

#### Deployment
In order to deploy and orchestrate the cloud infrastructure (storage, network, security, instances and  etc.), a tool called [Terraform](https://terraform.io) is used.
Terraform is a multi-platform tool which supports writing infrastructure as code for multiple different cloud providers such as Azure, AWS.
See the [Terraform docs](https://www.terraform.io/docs/index.html) for more information on how it works.
## Stack


# Get started
* Check out the **[[project information]]**.
* Install the **[[tools]]** for this project.
* Make sure you have setup all the **[[prerequisites]]**.

# How to develop
See **[[development]]**.

# How to deploy
See **[[deployment]]**.
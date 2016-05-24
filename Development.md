There are two choices for how you can work on this project.
* [Develop on just the Flask web app](#develop-on-the-flask-web-app).
* [Develop on the whole project in a local virtual environment](#develop-on-the-whole-project-in-a-virtual-environment).

## Developing on the Flask web app
### Requirements
First, make sure you have `Python` and `pip` installed.
To install Flask and any other requirements, run the following:

```
pip install -r requirements.txt
```

### Running Flask locally
To run Flask locally on `http://localhost:5000`, you need to do the following:

Setup the app by running the following command in the project folder:
```
python setup_app.py
```
This will generate a secret key, create a secret config file and initialize the database.

Then start the server by running:
```
python runserver.py
```

<br \>

## Develop on the whole project in a virtual environment
In order to develop on all parts of the project including the Flask app, Minecraft server setup, configuration management and deployment,
 
See the [Vagrant Docs](https://www.vagrantup.com/docs/) for more documentation on Vagrant.

### Requirements
Make sure you've installed all the required **[[tools]]** so you have Vagrant and VirtualBox installed.

### Development environment
The Vagrant environment is defined in [Vagrantfile](Vagrantfile).
It defines 2 different virtual machines which are listed below.
The aim is to replicate the different virtual machines that are deployed in production.
The virtual machines are configured and installed using Salt based on the Salt States and Pillars in [saltstack/](saltstack/) (see [Configuration management](#Configuration-management) for more details).

_Please note that the `mc` server require that the `master` server is up in order for Salt to get the configuration files from the master._

| VM Name | Role                     | Configuration Mgmt.        | IP              | Port-Forwarding                   | VM Memory |
|---------|--------------------------|----------------------------|-----------------|-----------------------------------|-----------|
| master  | Salt Master & Web Server | Master                     | 192.168.100.100 | Guest: 80, 5000, Host: 8080, 5000 | 1024 MB   |
| mc      | Minecraft Server         | Minion (depends on Master) | 192.168.100.101 | Guest: 25565, Host: 25565         | 1024 MB   |


### How to use Vagrant

> NOTE: It is recommended that you try out any changes you make from a clean Vagrant machine. 

#### Scenarios

##### Applying changes to Vagrant machine after editing Salt files
If you've made any changes in the Salt files such as states or pillars and want to apply these changes to your Vagrant machine you can do the following:

```
vagrant provision master
```
This will rerun the Vagrant provisioning step if the machine is already up and running. This will copy over the Salt master and minion configuration and try to apply the new Salt states.

You can also apply the Salt states directly from within the Vagrant machine. See the [[Salt]] page for more information on working with Salt.

 

### General commands
```
# List the status of the virtual machines in this environment
vagrant status

# Create/start the virtual machines in the environment
vagrant up

# Connect to virtual machine via SSH
vagrant ssh <machine name>

# Destroy the virtual machines in the environment
vagrant destroy

# Shutdown the virtual machines environment to save resources
vagrant halt

# Restart a virtual machine
vagrant reload <machine name>

### Scenario: Test changes in Minecraft server configuration
# Create/start Master and Minecraft servers
vagrant up master mc

# If Minecraft server already create, run provisioning steps again
vagrant provision mc
```
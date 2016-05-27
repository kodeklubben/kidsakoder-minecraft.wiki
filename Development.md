## Developing in Vagrant virtual environment
In order to develop on all parts of the project including the Flask app, Minecraft server setup, configuration management and deployment, we use virtual machines with Vagrant. See the [Vagrant Docs](https://www.vagrantup.com/docs/) for more documentation on Vagrant.

### Requirements
Make sure you've installed all the required **[[tools]]** so you have Vagrant and VirtualBox installed.

### Development environment
The Vagrant environment is defined in **[Vagrantfile](../blob/master/Vagrantfile)**.
It defines 2 different virtual machines which are listed below.
The aim is to replicate the different virtual machines that are deployed in production.
The virtual machines are configured and installed using Salt based on the Salt States and Pillars in **[/saltstack/](../blob/master/saltstack/)** (see [Configuration management](#Configuration-management) for more details).

_Please note that the `master` server needs to be up and running in order for the `mc` server to get its configuration._

| VM Name | Role                     | Config. Mgmt.        | IP              | Port-Forwarding                   | VM Memory |
|---------|--------------------------|----------------------------|-----------------|-----------------------------------|-----------|
| master  | Salt Master & Web Server | Master                     | 192.168.100.100 | Guest: 80, 5000, Host: 8080, 5000 | 1024 MB   |
| mc      | Minecraft Server         | Minion *(depends on Master)* | 192.168.100.101 | Guest: 25565, Host: 25565         | 1024 MB   |


### Getting started
> NOTE: You must be in the project directory when you run Vagrant commands in order for Vagrant to recognize the development environment defined in the **[Vagrantfile](../blob/master/Vagrantfile/)**.


#### Step 1: Checking the status of the current environment
You can list the status the machines in the current environment by running the following.
```
vagrant status
```

If you haven't created the machines already, you should see something like this: 

```
Current machine states:

master                    not created (virtualbox)
mc                        not created (virtualbox)

This environment represents multiple VMs. The VMs are all listed
above with their current state. For more information about a specific
VM, run `vagrant status NAME`.
```

#### Step 2: Bringing up the environment
You can bring up the whole environment by running the following.
```
vagrant up
```

This will create and start the two machines, `master` and `mc` and set them up.
Here's roughly what Vagrant does in the background:
* Checks if there's a copy of the virtual machine on disk
* Creates the virtual machine in VirtualBox 
* Starts up the virtual machine, sets up port forwarding and mounts project directories
* Installs Salt which configures the virtual machine

After the machines are up, they should display a message informing what you can do.
```
==> master: The Salt master and web server is up and running.
==> master: Use http://localhost:8080 for port 80.
==> master: Use http://localhost:5000 for port 5000.
...
==> mc: The Minecraft Forge server is up and running.
==> mc: Connect to localhost:25565 to play.
```


#### Step 3: Getting into the machines
You can SSH into the running machines in order to get access to the shell. 
Connect to the `master` machine by running the following:

```
vagrant ssh master
```

#### Step 4: Creating the initial secrets 

###### Go to project directory in the 
```
cd /opt/kidsakoder-minecraft/
```

###### Run setup_app.py to create secrets for the first time
```
python setup_app.py
```

###### Restart the Apache webserver
```
sudo service apache2 restart
```

#### Step 5: Taking down the environment
When you are done working on the environment you can either destroy or suspend it.

If you want to destroy the whole environment *(not reversible)* do the following:
```
vagrant destroy
```

If you want to continue working, but want to suspend it to save computer resources do the following:
```
vagrant suspend 
```


### Scenarios
#### Applying changes to machine after editing Salt files
> **Note:** It is recommended that you test your changes before committing them in a new and clean Vagrant machine. You can do this by simply running `vagrant destroy` followed by `vagrant up`. This ensures that the changes are consistent.

If you've made any changes in the Salt files such as states or pillars and want to apply these changes to your Vagrant machine you can do the following:

```
vagrant provision <machine-name>
```
This will rerun the Vagrant provisioning step if the machine is already up and running. This will copy over the Salt master and minion configuration and try to apply the new Salt states.

You can also apply the Salt states directly from within the Vagrant machine. See the [[Salt]] page for more information on working with Salt.
 
#### Restarting a machine
You can restart a machine by running the following:
```
vagrant restart <machine-name>
```

#### Rebuild a machine from scratch
If you run into an issue with a machine, or you just want to start from scratch you can rebuild individual machines by running the following:

```
# First destroy the machine
vagrant destroy <machine-name>

# Then create it again
vagrant up <machine-name>
```


## Developing on the Flask web app
Development on the Flask web app should be done on the `master` Vagrant machine.

### Where are my files?
> **WARNING:** Editing synced files in the Vagrant machine will affect files in your project directory.

Vagrant can mount directories on your host machine to the Vagrant machine. This means that the files on your machine are synced directly to the Vagrant machine. For the `master` machine, you can find the project files in the following directories:

```
/vagrant
/opt/kidsakoder-minecraft
```

See the **[Vagrantfile](../blob/master/Vagrantfile)** for how and which other directories are synced.


### Debugging Salt in Vagrant
If you are running into issues with how the machines are configured with Salt, then enable the Salt debugging option in the **[Vagrantfile](../blob/master/Vagrantfile)**.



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

## Testing
For simple unit testing we use Pytest. To run the test suite, simply run the following while in the virtual machine:
```
py.test
```
The unit tests are located in the **[tests/](../blob/master/tests/)** folder of the project. Pytest automatically detects any file starting with `test_`. Any method in these files starting with `test_` will be detected.

For more info about unit testing using Pytest in Flask visit the [Pytest docs](https://pytest.org/latest/contents.html) and [Flask-Testing](http://flask.pocoo.org/docs/0.10/testing).

We also use [Travis CI](https://travis-ci.com/) to automate the test process. Any time you push changes to GitHub, the test suite is executed automatically, decreasing the likelihood of a broken build. See the **[.travis.yml](../blob/master/.travis.yml)** file for the how that is setup.

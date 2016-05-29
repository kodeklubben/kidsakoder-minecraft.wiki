# Vagrant
We use [Vagrant](https://www.vagrantup.com/) for a consistent development environment that allows us to work and test most parts of the project in local virtual machines.
In short, Vagrant simplifies the workflow of managing virtual machines by defining an environment in a configuration file called `Vagrantfile` and supplying a simple command line interface.  

See the [Vagrant Docs](https://www.vagrantup.com/docs/) for more documentation on Vagrant.

## How is the development environment set up?
The development environment is defined in the defined in the **[Vagrantfile](../blob/master/Vagrantfile)**.
It defines 2 different virtual machines (listed below) that represents the deployment environment.
The virtual machines are configured with Salt, a configuration management tool, based on its states and pillars in **[/saltstack/](../blob/master/saltstack/)**.

See the [[Salt]] page for more information on Salt.


### Machines defined in the Vagrantfile
| VM Name | Role                     | Config. Mgmt.        | IP              | Port-Forwarding                   | VM Memory |
|---------|--------------------------|----------------------------|-----------------|-----------------------------------|-----------|
| master  | Salt Master & Web Server | Master                     | 192.168.100.100 | Guest: 80, 5000, Host: 8080, 5000 | 1024 MB   |
| mc      | Minecraft Server         | Minion *(depends on Master)* | 192.168.100.101 | Guest: 25565, Host: 25565         | 1024 MB   |

> **Note:** The `master` server needs to be up and running in order for the `mc` server to get its configuration.


## Getting started with Vagrant

### Step 1: Checking the status of the environment
> **Note:** You must be in the project directory when you run Vagrant commands in order for Vagrant to recognize the development environment.

Lets get started by checking the status of the environment.

You can list the status the machines in the current environment by running the following in a terminal:
```
vagrant status
```

If you haven't created the machines already, you should see something like the output below: 
```
Current machine states:

master                    not created (virtualbox)
mc                        not created (virtualbox)

This environment represents multiple VMs. The VMs are all listed
above with their current state. For more information about a specific
VM, run `vagrant status NAME`.
```

You can run `vagrant status` at any point to check the status of the machines.


### Step 2: Bringing up the environment
> **Note:** Vagrant uses virtual machines which are resource intensive. See the amount of memory needed [here](#machines-defined-in-the-vagrantfile).

> **Note:** Creating and provisioning Vagrant machines takes a little while so please be patient.


Lets start by bringing up just the `master` machine by running the following:
```
vagrant up master
```

After the machine is up, Vagrant should display a message like below and you should be good to go.
```
==> master: The Salt master and web server is up and running.
==> master: Use http://localhost:8080 for port 80.
==> master: Use http://localhost:5000 for port 5000.
```

If this is the first time you're using this project, you'll need to create a couple of secret files for the Flask web app in the next step.


### Step 3: Setup secrets file for Flask web app (optional)
For the Flask web app to work, we'll need to setup a few secret files first.

#### Connect to the Vagrant machine via SSH
First we need to connect to the `master` machine via SSH to get access to the shell.

Connect to the `master` machine by running the following:
```
vagrant ssh master
```

#### Run setup app and copy secrets
Navigate to the project directory inside the Vagrant machine:
```
cd /opt/kidsakoder-minecraft/
```

Run the `setup_app.py` Python file and say yes to the prompts:
```
python setup_app.py
```

Copy the `secret_config.py.template` to `secret_config.py`
```
cp flask_app/config/secret_config.py.template flask_app/config/secret_config.py
```

#### Restart the Apache web server
Restart the Apache web server by running:
```
sudo service apache2 restart
```

### Step 4: Verify that the Flask web app is up and running
The Flask web app should now be up and running on [http://localhost:8080](http://localhost:8080).

You can login to the site using the following credentials:
* **Username:** admin@mail.com
* **Password:** adminpass123


### Step 5: Bring up the Minecraft Forge server (optional)
> **Note:** Running a Minecraft server in a local virtual machine is bad for performance, however it works for testing and verifying mods.

If you want to test out the Minecraft Forge server with the ComputerCraft mod, you can bring it up the `mc` machine by running the following:
<pre>
vagrant up <b>mc</b>
</pre>

Just like with the `master` machine, when Vagrant is done it should display a message like so:
```
==> mc: The Minecraft Forge server is up and running.
==> mc: See saltstack/vagrant/grains/mc for which versions of Forge and ComputerCraft.
==> mc: Connect to localhost:25565 in Minecraft to play.
```

To play, simply connect to `localhost` in Minecraft.

As noted above, you can find out which versions of Forge and ComputerCraft it is running by looking at the Salt grains file in **[saltstack/vagrant/grains/mc](../saltstack/vagrant/grains/mc)**.


## Working with Vagrant
### Where are my files?
> **WARNING:** Editing synced files in the Vagrant machine will affect files in your project directory.

Vagrant can mount directories on your host machine to the Vagrant machine. This means that the files on your machine are synced directly to the Vagrant machine. For the `master` machine, you can find the project files in the following directories:

```
/vagrant
/opt/kidsakoder-minecraft
```

See the [Vagrantfile](../blob/master/Vagrantfile) for how and which other directories are synced.


### Taking down the environment
When you are done working on the environment you can either destroy or suspend it.

* If you want to destroy the whole environment do the following:

> **WARNING:** This action is **NOT** reversible.
```
vagrant destroy
```

* If you want to suspend it to so it can be resumed later, do the following:
```
vagrant suspend 
```


### Restarting a machine
You can restart a machine by running the following:
<pre>
vagrant reload <b>machinename</b>
</pre>


### Rebuilding a machine
If you run into an issue with a machine, or you just want to start from scratch you can rebuild individual machines by running the following:

<pre>
vagrant destroy <b>machinename</b>
vagrant up <b>machinename</b>
</pre>


### Applying changes to machine after editing Salt files
> **Note:** It is recommended that you test your changes before committing them in a new and clean Vagrant machine (see [rebuilding a machine](#rebuilding-a-machine). This ensures that the changes are consistent and will work everyone else as well.

If you've made any changes in the Salt files such as states or pillars and want to apply these changes to your Vagrant machine you can do the following:
<pre>
vagrant provision <b>machine-name</b>
</pre>

This will rerun the Vagrant provisioning step if the machine is already up and running. This will copy over the Salt master and minion configuration and try to apply the new Salt states.

You can also apply the Salt states directly from within the Vagrant machine. See the [[Salt]] page for more information on working with Salt.


### Debugging Salt in Vagrant
If you are running into issues with how the machines are configured with Salt, then enable the Salt debugging option in the [Vagrantfile](../blob/master/Vagrantfile).


### Running Flask manually
You can run Flask manually, using it's own development web server on port 5000.

Make sure you are connected to the `master` machine:
```
vagrant ssh master
```

Go to the project directory:
```
cd /opt/kidsakoder-minecraft
```

Then start the server by running:
```
python runserver.py
```

Flask should then be running on [http://localhost:5000/](http://localhost:5000/).
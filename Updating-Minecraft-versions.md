Minecraft and its mods get new releases fairly often so we need to keep up with new versions in the project as well.

As we use Salt, a configuration management tool, updating to new versions is pretty easy to do.

# What determines which versions are installed on a minion?
We use [Salt Grains](https://docs.saltstack.com/en/latest/topics/grains/) and Salt Pillar data to determine what version to install.

Salt Grains by default contains system information, however we add some extra information there which can be seen in the example below:
## Grain example for a Minecraft minion
<pre>
# The role of this machine.
<b>role: minecraft</b>

# Minecraft Forge server version. See /pillar/minecraft/forge/
<b>forge_version: 189</b>

# ComputerCraft mod version. See /pillar/minecraft/mods/computercraft/
<b>computercraft_version: 179</b>

# Determines how much memory Minecraft uses. See /pillar/minecraft/sizes/
<b>size: verysmall</b>
</pre>

These values map to Salt Pillar data located in **[/saltstack/pillar/minecraft/](../blob/master/saltstack/pillar/minecraft/)**


# How to update Salt for a new release/version
## Step 1: Create a new Salt pillar data file
 
We define the details for the different Minecraft aspects in Salt pillar files in the following locations:
* **Minecraft Forge Server:** **[saltstack/pillar/minecraft/forge/](../blob/master/saltstack/pillar/minecraft/forge/)**
* **ComputerCraft:** **[saltstack/pillar/minecraft/mods/computercraft/](../blob/master/saltstack/pillar/minecraft/mods/computercraft)**



## Step 2: Update the grains file 




## Grains in the Vagrant development environment
The `mc` machine in the development environment uses a grains file defined in the **[Vagrantfile](../blob/master/Vagrantfile)**.

You can change the versions in **[saltstack/vagrant/grains/mc](../blob/master/saltstack/vagrant/grains/mc)**.

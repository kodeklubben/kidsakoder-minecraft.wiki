Minecraft and its mods get new releases fairly often so we need to keep up with new versions in the project as well.

As we use Salt, a configuration management tool, updating to new versions is pretty easy to do.

# How are Minecraft versions defined?
We use [Salt Grains](https://docs.saltstack.com/en/latest/topics/grains/) and [Salt Pillar](https://docs.saltstack.com/en/latest/topics/pillar/) data to determine what version to install.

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

These values map to Salt Pillar data located in **[saltstack/pillar/minecraft/](../blob/master/saltstack/pillar/minecraft/)**


# How to update for a new version
## Step 1: Create a new Salt pillar data file
 
We define the versions in Salt pillar files in the following locations:
* **Minecraft Forge Server:** **[saltstack/pillar/minecraft/forge/](../blob/master/saltstack/pillar/minecraft/forge/)**
* **ComputerCraft:** **[saltstack/pillar/minecraft/mods/computercraft/](../blob/master/saltstack/pillar/minecraft/mods/computercraft)**

Here is an example for **Minecraft Forger Server version 1.8.9**:
<pre>
<b>minecraft:</b>
  <b>forge:</b>
    <b>jar_name:</b> forge-1.8.9-11.15.1.1722-universal.jar
    <b>link:</b> http://files.minecraftforge.net/maven/net/minecraftforge/forge/1.8.9-11.15.1.1722/forge-1.8.9-11.15.1.1722-installer.jar
    <b>checksum:</b> sha1=49e4e6a9509e77c8649c95c01b29e8e120db3c70
</pre>

When you want to add a new versions do the following:
* Copy one of the earlier versions of the same package
* Update the `link` URL to the new version
* Download the `.jar` file and generate the SHA1 checksum of the file
  * **Windows:** Run the following command `certutil -hashfile <filename> SHA1`
  * **Linux:** Simply run `sha1sum <filename>`


## Step 2: Update the grains file for Vagrant
The `mc` machine in the development environment uses a grains file defined in the **[Vagrantfile](../blob/master/Vagrantfile)**.

You can change the versions in **[saltstack/vagrant/grains/mc](../blob/master/saltstack/vagrant/grains/mc)**.

> **Note:** Make sure to test new versions in the development environment first.


## Step 3: Update the grains file for Salt Cloud minions
Salt Cloud minions define their grains in the Salt Cloud profiles.

You can change the versions or create new profiles in **[saltstack/pillar/cloud.sls](../blob/master/saltstack/pillar/cloud.sls)**.
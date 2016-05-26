## What is Salt?
[SaltStack platform or Salt](http://saltstack.com/community/) is a Python-based open source configuration management software and remote execution engine. 

See the [Salt Docs](https://docs.saltstack.com/en/latest/) for more information.


## How is Salt setup?
We are using Salt version **2015.8.10**.

### Files layout
```
saltstack/
├── etc
├── pillar
├── reactor
├── salt
└── vagrant
```

### The Top file
See the [Salt Top file docs](https://docs.saltstack.com/en/latest/ref/states/top.html) for more information.


### Salt Grains
**[saltstack/pillar/top.sls](../../blob/master/saltstack/pillar/top.sls)** and **[saltstack/salt/top.sls](../../blobs/master/saltstack/pillar/top.sls)**

###### Grain file for Minecraft minion
```
# The role of this machine.
role: minecraft

# Minecraft Forge server version. See /pillar/minecraft/forge/
forge_version: 189

# ComputerCraft mod version. See /pillar/minecraft/mods/computercraft/
computercraft_version: 179

# Determines how much memory Minecraft uses. See /pillar/minecraft/sizes/
size: verysmall

# OPTIONAL: Point to a Minecraft world zip in /srv/minecraft/worlds/
minecraft_world: nameofminecraftworld.zip
```

## Working with Salt
#### Getting the status of minions
Check status of all minions. *NOTE: This is not a real ICMP ping, but a Salt test.*
```
salt '*' test.ping
```

Check status of a single minion.
```
salt minion01 test.ping  
```

#### Applying state changes to minions
First do a dry run to see what state changes will be applied.
```
salt minion01 state.apply test=True
```

Actually apply the state changes to the minion.
```
salt minion01 state.apply
```

#### Getting pillar and grain information
You can read out the pillar and grain data for minion by running the following.

```
salt minion01 pillar.items
```
```
salt minion01 grains.items
```

#### Creating password hashes for users
See [Salt Shadow Module docs](https://docs.saltstack.com/en/latest/ref/modules/all/salt.modules.shadow.html#salt.modules.shadow.gen_password) for more information.


## Salt Cloud

### Salt Event System
The Salt Event System is used to fire off events enabling third party applications or external processes to react to behavior within Salt.
It is used in the project to apply Salt states when Salt Cloud finished provisioning a new minion.

See [Salt Event docs](https://docs.saltstack.com/en/latest/topics/event/) for more information.

#### Listening to the Salt Event bus
Print out the event bus for debugging.
```
salt-run state.event pretty=True
```
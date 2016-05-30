# What is Salt?
[Salt](http://saltstack.com/community/) is a Python-based open source configuration management software and remote execution engine. 

See the [Salt Docs](https://docs.saltstack.com/en/latest/) for more information.


## How is Salt setup?
We are using Salt version **2015.8.10**.

### Files layout
<pre>
<b>saltstack/</b>
├── <b>etc/</b>      // Salt master and minion configurations
├── <b>pillar/</b>   // Salt Pillar
├── <b>reactor/</b>  // Salt Reactor
├── <b>salt/</b>     // Salt States
└── <b>vagrant/</b>  // Salt files and keys for Vagrant
</pre>


### The Top files

* **[`saltstack/salt/top.sls`](../blob/master/saltstack/salt/top.sls)**
* **[`saltstack/pillar/top.sls`](../blob/master/saltstack/pillar/top.sls)**

See the [Salt Top file docs](https://docs.saltstack.com/en/latest/ref/states/top.html) for more information.


### Salt Grains
#### Example \grain file for Minecraft minion
```
# The role of this machine.
role: minecraft

# Minecraft Forge server version. See /pillar/minecraft/forge/
forge_version: 189

# ComputerCraft mod version. See /pillar/minecraft/mods/computercraft/
computercraft_version: 179

# Determines how much memory Minecraft uses. See /pillar/minecraft/sizes/
size: verysmall
```

## Working with Salt
> **Note:** Most of these commands should be run in a terminal on the Salt `master` server.

### Getting the status of minions
> **Note:** This is not a real ICMP ping, but rather a Salt test.

Check status of all minions:
```
salt '*' test.ping
```

Check status of a single minion:
```
salt minion01 test.ping  
```


### Applying state changes to minions
First do a dry run to see what state changes will be applied:
```
salt minion01 state.apply test=True
```

Actually apply the state changes to the minion:
```
salt minion01 state.apply
```


### Getting pillar and grain information
You can read out the pillar and grain data for minion by running the following:
```
salt minion01 pillar.items
```
```
salt minion01 grains.items
```


## Salt Cloud



## Debugging Salt
### Salt Event System
The Salt Event System is used to fire off events enabling third party applications or external processes to react to behavior within Salt.

See [Salt Event](https://docs.saltstack.com/en/latest/topics/event/) for more information on the Salt Event bus.

#### Listening to the Salt Event bus
Print out the event bus for debugging:
```
salt-run state.event pretty=True
```

### Salt documentation
Salt has some pretty good documentation for debugging Salt that is worth checking out: 

* [Troubleshooting Salt](https://docs.saltstack.com/en/latest/topics/troubleshooting/)
* [Troubleshooting Salt Cloud](https://docs.saltstack.com/en/latest/topics/cloud/troubleshooting.html)
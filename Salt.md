## What is Salt?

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


## Salt Cloud

##### Salt Event Bus
See Salt [docs](https://docs.saltstack.com/en/latest/topics/event/) for more information.

###### Debugging Salt events 
```
# Listen to Salt's event bus
salt-run state.event pretty=True
```
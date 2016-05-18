## What is Salt?

## Working with Salt

###### Get the status of minions
```
salt-run manage.status
```

###### Do a dry run to see what will be changed
```
salt <minion> state.apply test=True
```

###### Apply changes 
```
salt <minion> state.apply
```



## Salt Cloud

##### Salt Event Bus
See Salt [docs](https://docs.saltstack.com/en/latest/topics/event/) for more information.

###### Debugging Salt events 
```
# Listen to Salt's event bus
salt-run state.event pretty=True
```
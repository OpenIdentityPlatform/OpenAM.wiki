## For one instance in cluster

Goto [[Configuration]] > [[Servers and Sites]] > [[Default Server Settings]] > [[Advanced]] and add:

``` 
XUI.enable=false
```

or change java system property:

``` bash
-DXUI.enable=false
```

## For all instances in cluster 

Goto [[Configuration]] > [[Servers and Sites]] > Select server > [[Advanced]] and add:

``` 
XUI.enable=false
```
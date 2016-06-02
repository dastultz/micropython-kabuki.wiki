Many operations can be performed on a node. But you need a node to start with. The inputs provided by Kabuki are nodes. You can create nodes from other sources as well.

Finally, you can create a node from a literal value like so:

`n = kabuki.node_from_value(5)`

This isn't terribly useful because you can usually pass in a literal in place of a node for some other operation. So you can do this:

```python
n1 = kabuki.node_from_value(5)
n2 = kabuki.node_from_value(3)
n3 = n1.mul(n2)
n3.value # 15
```

but you'll likely do something like this instead:

```python
n1 = ... from some input
n2 = ... from some other operation
n3 = n1.mul(n1)
```





###`add`

###`sub`

###`mul`

###`div`

###`neg`

###`abs`
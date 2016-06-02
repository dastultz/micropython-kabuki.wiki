
Once you have your nodes you can create more nodes by operating on them. Each operation returns a node that represents the result of the entire chain that precedes it. Here are the basic math operators. Many of these examples use a literal value as the second operand but you can use any other node as well, thus "mixing" signals.

###`add`

`n2 = n1.add(2)`

###`sub`

`n2 = n1.sub(2)`

###`mul`

`n2 = n1.mul(2)`

###`div`

`n2 = n1.div(2)`

###`neg`

`n2 = n1.neg()`
Negate will change 2 to -2 or True to False (and vice versa, of course).

###`abs`

`n2 = n1.abs()`

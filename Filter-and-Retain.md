Several methods are available to filter values along with the inverse, retain values. Kabuki moves values from inputs to outputs, but we're not talking about "streams" or "collections" of data. A main loop simply runs over all the outputs and recalculates the values feeding the outputs. So filtering and retaining does not remove values in any way, but replaces values with zero. Nodes are chained together to "influence" each other and zero suggests "no influence". The [README](https://github.com/dastultz/micropython-kabuki) has examples of filter and retain being used to turn LEDs on and off.

###Filter Above

`n1.filter_above(n2)`

Values of `n1` that are higher than the value of `n2` are changed to zero. `n2` can be a number, literal, or a node. Note that if `n1 and `n2` are nodes, the value of both can change each round.

###Filter Below

`n1.filter_below(n2)`

Values of `n1` that are lower than the value of `n2` are changed to zero.

###Filter Between

`n1.filter_between(n2, n3)`

Values of `n1` that are between the value of `n2` and `n3` are changed to zero. This method is "inclusive" meaning values equal to the end points of the range are changed to zero.

###Retain Between

`n1.retain_between(n2, n3)`

Values of `n1` that are between the value of `n2` and `n3` are kept unchanged. All values outside the range are changed to zero. This method is "inclusive" meaning values equal to the end points of the range are unchanged.

Values from a node can be "mapped" to another range. In the [README](https://github.com/dastultz/micropython-kabuki) file there is an example of mapping a PPM signal to a servo. The PPM input produces values in the range of 1000 to 2000. You can set the position of a servo in degrees of angle in the range of +/- 90. So we want to "compress" the input range of 1000 to 2000 down to 90 to -90. Likewise you could stretch a range or even invert a range. In this case we make it so 1000 changes to -90 and 2000 changes to 90, and of course 1500 changes to 0.

`n1.map(in_start, in_end, out_start, out_end)`

The value of `n1` is made to conform to the range described by the arguments to the method. `in_start` to `in_end` is the input range. `out_start` to `out_end` is the output range. Note that the names "low" and "high" are not used since they values could be in either order.

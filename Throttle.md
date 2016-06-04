Kabuki can be run a number of ways, the easiest is a main loop that repeats as fast as possible forever. The arrangement of interconnected nodes is generally fixed, thus all the calculations are fixed per loop. If your program is complex this can result in a rather low frame rate.

You might have a number of inputs that have complex calculations hanging off them but the frame rate isn't that important. At the same time you need some critical outputs to refresh at a higher rate.

Nodes can have multiple nodes upstream feeding them values. A given node can feed multiple downstream nodes as well. Since a given node may be called upon multiple times per loop to provide a value (that doesn't change per loop) we don't want to rerun expensive calculations. So once a node's value is calculated in a frame, the value is cached until the entire node web is updated.

This caching can be extended beyond a single frame with the `throttle` operation (as well as the `ThrottledIn` input described under the inputs section). With the `throttle` operation you specify a time in milliseconds where the upstream value will not be calculated a second time.

Here is an enhanced example from the README page that adds throttling both to inputs and nodes:

```python
acc_in = AccelIn()
kabuki.poll_input(ThrottledIn(acc_in, 10))
acc_y = acc_in.y()
acc_y = acc_y.reduce_noise(12).throttle(10)

tilt = 30
led_1_op = acc_y.filter_above(-tilt).throttle(10)
led_2_op = acc_y.retain_between(-tilt, 0).throttle(10)
led_3_op = acc_y.retain_between(1, tilt).throttle(10)
led_4_op = acc_y.filter_below(tilt).throttle(10)

kabuki.wire_output(led_1_op, LedOut(1))
kabuki.wire_output(led_2_op, LedOut(2))
kabuki.wire_output(led_3_op, LedOut(3))
kabuki.wire_output(led_4_op, LedOut(4))

kabuki.enable_profiling()
```

The last line will have Kabuki print the number of frames per second. You can tweak your throttle values and observe the effect. Here I've used 10 ms for every throttle. It might be a good idea to use slightly different values like 9, 10, 11, 12, etc. so the various calculations don't all land on the same frame. I didn't explore this at all so there may be randomness caused by variable calculation costs that introduce some degree of overlap.


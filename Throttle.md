Kabuki can be run a number of ways, the easiest is a main loop that repeats as fast as possible forever. The arrangement of interconnected nodes is generally fixed, thus all the calculations are fixed per loop. If your program is complex this can result in a rather low frame rate.

You might have a number of inputs that have complex calculations hanging off them but the frame rate isn't that important. At the same time you need some outputs to refresh at a higher rate.

Nodes can have multiple nodes upstream feeding them values. A given node can feed multiple downstream nodes as well. Since a given node may be called upon multiple times per loop to provide a value (that doesn't change per loop) we don't want to rerun expensive calculations. So once a node's value is calculated in a frame, the value is cached until the entire node web is updated.

This caching can be extended beyond a single frame with the `throttle` operation (as well as the `ThrottledIn` input described under the inputs section). With the `throttle` operation you specify a time in milliseconds where the upstream value will not be calculated a second time.


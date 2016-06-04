###Reduce Noise

I don't know where this one goes or even if I like it. I was working with the accelerometer on the Pyboard and noticing it's a bit noisy. I wanted to make something where you tilted the board from left to right and a light would come on at the mid point. Problem is, the noise causes the light to flicker close to the change point. The idea here was not to average (and smooth) the signal but to reduce rapid changes in direction of the signal.

`n2 = n1.reduce_noise(3)`

`n1` produces some kind of variable signal, sometimes it climbs, sometimes it drops, sometimes it hovers but shakes. If it rises then falls, we want to put some kind of constraint on how much it needs to change in the downward direction before we allow lower values through. This would be better with a picture but let's say the signal rises 5 units per frame, then it drops 2, then rises 7 more. We would rather not register that brief change in direction. So reduce noise of 3 means it rises some amount, enough to establish a rising trend, then any reverse in direction needs to be more than 3 before we let the lower value through (the higher peak value would be repeated).

This operator did do the trick in reducing the flicker but I haven't gotten around to graphing the result. This approach is superior to averaging in that it's faster to calculate and doesn't introduce latency. But it's probably not as smooth. I'll have to take a closer look.
In this example we will put together the control system for the simple 4-legged walking robot described [here](http://www.instructables.com/id/simpleWalker-4-legged-2-servo-walking-robot/). This robot has only 2 servos for output and we'll control it with only 2 inputs from an R/C radio.

I built one of these from acrylic cut on a laser cutter. It's a pretty clever design with the servos tilted in towards each other to allow for a crude but effective lifting of the feet.

Here is a diagram of the simple walker. The left image is the neutral position, the right represents the range of motion. The leg pairs move 30 degrees to each side. 

###Simple Walker Diagram

![](images/walker_straight.png)


We'll start coding with some imports:

```python
import kabuki
import pyb
from kabuki.operators import Cycler
from kabuki.pyboard.inputs import PpmIn
from kabuki.pyboard.outputs import ServoOut
from kabuki.timing import Profiler
from ppm_decoder import Decoder
```

We're going to have an input to control the speed, both forward and reverse. This comes from a standard R/C radio system. 

```python
ppm = PpmIn("X1")

speed = (ppm
    .channel(1)
    .map(1000, 2000, -5, 5)
    .filter_between(-0.5, 0.5)
    .throttle(10)
)
```

What we've done here is create an input, `PpmIn` which reads a PPM frame on the `X1` pin. This input depends on the PPM frame decoder found [here
](https://github.com/dastultz/micropython-ppm-decoder). The PPM frame contains the signals of all channels from the receiver. We'll read channel 1 here.

A given channel has values in the range of 1000 to 2000 for milliseconds of duty cycle. We want to translate this to the range of positive five to negative five. This range was determined by experimentation once the whole program was completed and relates to the length of time of the full walk cycle. We chain a `map` operator which will "stretch" or "compress" values from one range to another. By default the `map` operator also "constrains" the value such that it is always within the output range (so both 1000 and 900 in this case would map to -5).

The input signal has a little noise in it which is to say the duty cycle varies even when your hands are off the stick. We don't want the walker to creep along ever so slowly. So we chain on a `filter_between` operation to create a "dead band" around the neutral position.

Finally, we don't need super high resolution readings from the PPM input. So we add a `throttle` operation that says "don't sample less than 10 milliseconds apart", or cache the last read for 10ms.

The right side image above shows the legs "in sync" so to speak, both are at the extreme position. This symmetric motion actually is not productive. Which way is forward? There isn't any difference between forward and reverse motion. We need to offset the front from the back a bit. 

Here is a graph of the key frames we will use for the "animation" of the walking motion:

![](images/key_frames.png)

The red line is the front, the blue the rear (it doesn't really matter, I don't know which end of this thing in "the front"). So the front leg reaches its extreme just before the rear. When we reverse direction we need to reverse the offset as well. 

```python
# +1 for forward, -1 for reverse
forward_reverse = speed.div(speed.abs())
front_offset = forward_reverse.mul(5)
rear_offset = front_offset.neg()
```

We take the speed value and divide it by the absolute value of itself. That gives us a node that is either +1 or -1 depending on if the joystick is above or below the halfway point. This feels a little "crafty", maybe I'll think of something better later.

We take the direction and multiply it by 5 to get the offset for the front. The rear is then the negation of the front. So the front and back are offset by 10 units. The significance of 10 will become clear next.

```python
cycler = Cycler(100, speed)
```

Here we introduce the Cycler. The Cycler is a key frame animation system. We declare the length of the animation to be 100 units. This value is arbitrary and related to the offset of 10 above and the speed scaling value of 5/-5 in the speed mapping above. The speed is, as you might guess, the speed at which the animation plays, which is the amount the position changes each loop.

```python
front = cycler.channel([
    (front_offset.add(10), 0),
    (front_offset.add(35), 30),
    (front_offset.add(60), 0),
    (front_offset.add(85), -30)
])
kabuki.wire_output(front, ServoOut(2))
```

Next we create a "channel" off the cycler we can add key frames to. The position in time and the values of the keys are dynamic, or at least at this point the position in time is dynamic, the value is fixed at +/- 30 degrees. Then we wire the animated channel to servo #2.

```python
rear = cycler.channel([
    (rear_offset.add(10), 0),
    (rear_offset.add(35), -30),
    (rear_offset.add(60), 0),
    (rear_offset.add(85), 30)
])
kabuki.wire_output(rear, ServoOut(3))
```

Finally we do the same for the rear legs. That's all we need for forward and backward walking. Next, we'd like to make it turn. 

###Turning

![](images/walker_turn.png)

The strategy for turning is to compress the swing of the legs to one side or the other. Here we change the front leg range from (30 to -30) to (0 to -30). If you look back up at the key frame setup, you see 4 lines where the second argument is the literal position value (0, -30, 0, and 30). The zero is the neutral position, 30 and -30 the extremes. We need to change these literal values to nodes so we can influence them.

```python
turn = (ppm
    .channel(0)
    .map(1000, 2000, -0.5, 0.5)
    .filter_between(-0.05, 0.05)
    .throttle(10)
    )
```

We create a new input off the PPM for channel 0. This is just like forward/backward, just with different numbers.

The end point of the clockwise swing of the front leg will vary from 30 for straight to 0 for a left turn. This same end point will be at 30 for a right turn as well so we're not going to map the full input range of (-0.5 to 0.5) to (0 to 30). We want to map (-0.5 to 0) to (0 to 30). Again, `map()` will constrain the output to the given range, therefore all values from 0 to 0.5 will map to 30.

```python
swing_right = turn.map(-0.5, 0.0, 0, 30)
swing_left = turn.map(0.0, 0.5, -30, 0.0)
```

The counter-clockwise swing `swing_left` addresses the other end of the movement. The neutral point will vary from -15 to 15. We'll map this full range to the input.

```python
neutral = turn.map(-0.5, 0.5, 15, -15)
```

I've installed the servos in opposing position, so we don't need a left-biased neutral for the front and a right-biased neutral for the rear. The one neutral node gets phyiscally flipped.

```python
front = cycler.channel([
    (front_offset.add(10), neutral),
    (front_offset.add(35), swing_right),
    (front_offset.add(60), neutral),
    (front_offset.add(85), swing_left)
]).throttle(15)
kabuki.wire_output(front, ServoOut(2))
```

Finally, we replace the literal values in the Cycler channels with the new dynamic nodes. For the rear we swap the left and right swings. Here's the full program with a number of `throttle()` calls to improve performance.

```python
import kabuki
import pyb
from kabuki.operators import Cycler
from kabuki.pyboard.inputs import PpmIn
from kabuki.pyboard.outputs import ServoOut
from kabuki.timing import Profiler
from ppm_decoder import Decoder

ppm = PpmIn("X1")

speed = (ppm
    .channel(1)
    .map(1000, 2000, -5, 5)
    .filter_between(-0.5, 0.5)
    .throttle(10)
)

turn = (ppm
    .channel(0)
    .map(1000, 2000, -0.5, 0.5)
    .filter_between(-0.05, 0.05)
    .throttle(11)
)

# +1 for forward, -1 for reverse
forward_reverse = speed.div(speed.abs())
front_offset = forward_reverse.mul(5)
rear_offset = front_offset.neg()

neutral = turn.map(-0.5, 0.5, -15, 15).throttle(12)
swing_right = turn.map(-0.5, 0.0, 0.0, 30).throttle(13)
swing_left = turn.map(0.0, 0.5, -30, 0.0).throttle(14)

cycler = Cycler(100, speed)

front = cycler.channel([
    (front_offset.add(10), neutral),
    (front_offset.add(35), swing_right),
    (front_offset.add(60), neutral),
    (front_offset.add(85), swing_left)
]).throttle(15)
kabuki.wire_output(front, ServoOut(2))

rear = cycler.channel([
    (rear_offset.add(10), neutral),
    (rear_offset.add(35), swing_left),
    (rear_offset.add(60), neutral),
    (rear_offset.add(85), swing_right)
]).throttle(16)
kabuki.wire_output(rear, ServoOut(3))
```

One thing you might notice is that when turning, the range of motion is compressed but the time is not. Therefore it moves slower when turning. Can you figure out how to influence the `speed` node with the `turn` node to speed up the swing and thus maintain a constant speed?


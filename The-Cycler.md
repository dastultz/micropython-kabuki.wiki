In the introduction I described a 2-wheeled differential drive robot with 3 proximity sensors. The network of nodes simply speeds up and slows down the wheels. But we want to do something more exiting! We want to make robots walk or articulated arms gesture.

A common first project for an animator is to make a "walk cycle" where you animate a cartoon character through a repeating pattern of walking. Legged robots come in several forms such as a hexapod or a simple 2-servo 4-legged walker detailed elsewhere on this wiki.

Kabuki provides for key frame animation via the `Cycler`. In the `Cycler` you have a 2 dimensional space with "time" along the bottom and "value" on the vertical axis. The time or X axis is not real time, you can move through it fast, slow, stop or even go backwards. You can add multiple "channels" to the cycler which will produce a changing value.

Let's start with a simple example. In the README a simple example turns an LED on and off in response to a button being pressed. Let's make the light blink instead:

```python
delta = 0.01
length = 6
cycler = Cycler(length, delta)
keys = [(0, 0), (1, 1), (2, 1), (3, 0)]
led_blinker = cycler.channel(keys)

kabuki.wire_output(led_blinker, LedOut(1))
```

`length` is the X axis of the cycler animation. `delta` is the amount to move on the X axis per frame. As with many parts of Kabuki, we're using literals here but you can use other nodes instead. It's probably best to use a fixed value for the length and then vary the delta to change the speed.

`keys` are the key frame values. We are essentially plotting X/Y values on a graph. As the cycle "plays" the current position changes with each frame and `led_blinker`, the "channel" produces a value that is an interpolation of the keys on either side of the current position. 

As you can probably guess with a delta of 0.01 and a length of 6, we're going to get a lot of values between 0 and 1. So with keys at positions 0 and 3 of zero (and the rest of the length up to 6 having zero value) we end up with nearly every position from 0 to 3 having a non-zero value and every position from 3 to 6 having a zero value. This gives us a duty cycle of 50% on zero to non-zero values. `LedOut` works by turning the light on for any non-zero value and off for any zero value. This blinks the light equal on/off times.

Keep in mind that the key tuples can be literals as above or they can be nodes. This means you can change the "shape" of the animation as well as control the speed. 

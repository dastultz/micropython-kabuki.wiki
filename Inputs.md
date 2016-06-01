Kabuki runs on any platform that runs Python, of course. There may eventually be optimizations that bind it to Micropython. At the present it is intended for the Pyboard and thus has support for Pyboard specific hardware.

###`UserSwitchIn`

This input wraps the `pyb.Switch` class. The state of the switch is polled when you request the value of the node.

`kabuki.wire_output(UserSwitchIn(), LedOut(1))`

Here we wire the switch directly to an LED. We don't register the switch to be polled. Here we are registering the output (`LedOut`) and specifying the node the LED is to get it's state from. In each loop, Kabuki iterates over the outputs registered and copies the value of the node to the output.

###`AccelIn`

This input wraps the `pyb.Accel` class. `AccelIn` uses `filtered_xyz()` to get all three axes values. As such it is registered as an input to be polled with each loop. In the main loop Kabuki will poll all the registered inputs before updating all the outputs.

You create nodes for axis/axes you wish to monitor:

```
acc_in = AccelIn()
kabuki.poll_input(acc_in)
acc_y = acc_in.y()
```

`acc_y` is now a node which you can chain further operations on or connect to an output. See the [README](https://github.com/dastultz/micropython-kabuki) for an example.

###`PpmIn`

The "robots" I'm working on are not purely autonomous, I like to do the driving, so a Radio Control system is usually at hand. Kabuki uses a PPM frame decoder which I wrote but apparently haven't gotten around to uploading to GitHub. Here's a simple example:

```
ppm = PpmIn("X1")
channel = ppm.channel(2)
servo = channel.map(1000, 2000, -30, 30)

kabuki.wire_output(servo, ServoOut(2))
```

Instantiate `PpmIn` with the name of the pin the signal is coming in on. Then create a node for the channel you want to monitor (zero-based, so channel 1 is "0"). The value for a channel is in the range of 1000 to 2000 which is the milliseconds of the duty cycle for the selected channel. Here we map the channel input value to a range in degrees for a servo output.

###`ThrottledIn`

This is effectively an input wrapper. The idea behind throttling is to save some CPU cycles. You might have an input source that is expensive to read and it's not useful to try to read it at a high sample rate. The accelerometer on the Pyboard is a good example of this. The best the accelerometer can do is about 120Hz. Here we create a `ThrottledIn` to wrap the accelerometer and read the input no more frequently than 10 milliseconds:

```
acc_in = AccelIn()
kabuki.poll_input(ThrottledIn(acc_in, 10))
acc_y = acc_in.y()
...
```

This results in the accelerometer being read 100 times a second. The most recent value of the accelerometer is cached by `ThrottledIn` when reads are under the specified time period.

That's all I've needed so far. Certainly I need a digital pin input (with a debounce operator to go with it) and an analog input.
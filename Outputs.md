Kabuki runs on any platform that runs Python, of course. There may eventually be optimizations that bind it to Micropython. At the present it is intended for the Pyboard and thus has support for Pyboard specific hardware.

###`LedOut`

This is a wrapper around `pyb.LED`. A value of 0 or False will turn the light off, all other values turn the light on. Here's the "hello world" example, "1" indicates the LED number to control:

```
kabuki.wire_output(UserSwitchIn(), LedOut(1))
```

###`ServoOut`

This is a wrapper around `pyb.Servo`. The value sent to `ServoOut` is the angle to move the servo to. "2" is the pin of the servo to control.

```
acc_in = AccelIn()
kabuki.poll_input(acc_in)
acc_y = acc_in.y().map(-20, 20, -30, 30)

kabuki.wire_output(acc_y, ServoOut(2))
```

I'll need to make a digital output, maybe a PWM output.

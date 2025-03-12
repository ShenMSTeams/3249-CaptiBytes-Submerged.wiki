# SuperSecretLib5000 (SSL5k)

## Current Features:

* ### **Init: Function**

    * Parameters:
        * `drive_l: int` (port)
        * `drive_r: int` (port)
        * `attach_l: int` (port)
        * `attach_r: int` (port)
        * `sensor_l: int` (port)
        * `sensor_r: int` (port)

* ### **Forward: Function**

    * Parameters - Positional:
        * `dist: int` (num centimeters)
        * `stop: bool` (True/False)
        * `run_until: lambda` (ssl5k.sensor callable)
    * Parameters - Keyword:
        * `velocity: int` (num degrees/sec)
        * `acceleration: int` (num 1..10000 degrees/sec$^2$)
        * `assist: bool` (True/False)

* ### **Turn: Function**

    * Parameters:
        * `theta: int` (num degrees)
        * `stop: bool` (True/False)

* ### **Attachment: Function**

    * Parameters:
        * `degrees: int` (num degrees)
        * `attach_port: str` ("left"/"right"/"both")

* ### **Sensor: Function**

    * Parameters:
        * `sensor_type: str` ("color")
        * `sensor_port: str` ("left"/"right")
        * `expected: int` (num color -1..10)

***

## How to Install and Use SSL5k:

### **Installation:**

You can find SSL5k in our GitHub repository here:
https://github.com/ShenMSTeams/3249-CaptiBytes-Submerged

You only need to download the SuperSecretLib5000.py file from there. We need one other thing for
installing SSL5k, mpremote.
mpremote is a command line utility that provides you with many tools to manage the filesystem and
run code on a MicroPython device. Since LEGO Spike hubs use MicroPython, this is exactly what we
need.

To install mpremote on your computer, follow these steps:
https://docs.micropython.org/en/latest/reference/mpremote.html

Once you have mpremote installed, run `mpremote ls` to see the root of the Spike hub's filesystem.
This is where we will be installing SSL5k. Run `mpremote cp ~/path/to/your/SuperSecretLib5000.py :/`
to copy the SuperSecretLib5000.py file onto your Spike hub.
You can then run `mpremote cat /SuperSecretLib5000.py` to verify that the previous command worked as
intended.

### **Usage:**

When you make a new project in the LEGO Spike Prime app, you can just add: 

```python
import SuperSecretLib5000 as ssl5k  # Import the Library and set the name to something shorter
from hub import port  # So we can set ports in `ssl5k.init()`
import runloop
```

to the top of the file to use SSL5k.

SSL5k has five main functions: init, forward turn, attachment and sensors. It also has a reset_gyro
function to reset the bot's gyro sensor and an exit function to end the program manually.

`ssl5k.forward()` has four main parameters: dist, stop, run_until and three optional parameters:
velocity, acceleration and assist.
* `dist` is the distance the bot will move in centimeters. This can also be set to a negative value
    to make the bot move backwards.
* `stop` controls whether or not the bot will be issued a stop command at the end of the function.
    This parameter is not strictly required and has a default value of False. This will be explained
    in more depth later.
* `run_until` is a callable (lambda) that is set to a `ssl5k.sensor()` call (explained later). It
    can be used to stop the motors when certain colors are detected on the field or when something
    is a certain distance away and when force is applied. This parameter is not strictly required
    and has a default value of None, meaning that sensors will not be checked for expected values.
* `velocity` is the speed of the bot in degrees/sec. This parameter has a default value of 360
    degrees/sec.
* `acceleration` controls the bot's acceleration in degrees/sec$^2$. This parameter has a default
    value of 10000, which is effectively no acceleration.
* `assist` tells the bot if it should use gyro assist or not (explained later).

`ssl5k.turn()` has three main parameters, theta, stop, run_until and one optional parameter:
velocity.
* `theta` is the degrees left or right that you want the bot to turn. Left is negative and right is
    positive.
* `stop` acts the same as in `ssl5k.forward()`.
* `run_until` acts the same as in `ssl5k.forward()`. NOTE: Depending on the location of the sensor
    being checked, you may get different results. We recommend playing around with it to see what
    works best. (Ex. If you are checking a color sensor on the left side of the bot while turning
    left, your bot might stop at a weird angle.)
* `velocity` acts the same as `ssl5k.forward()`, although the default value is 180 because tank
    turns turn both wheels opposite directions so the velocity is multiplied.

## Example Programs:

# SuperSecretLib5000 (SSL5k)

## Current Features:

* ### **Forward_Assist: Boolean**
  * Default: False

* ### **Init: Function**

  * Parameters:
    * `drive_l: int` (port)
    * `drive_r: int` (port)
    * `attach_l: int` (port)
    * `attach_r: int` (port)
    * `sensor_l: int` (port)
    * `sensor_r: int` (port)

* ### **Forward: Function**

  * Parameters:
    * `dist: int` (num centimeters)
    * `stop: bool` (True/False)
    * `run_until: lambda` (ssl5k.sensor callable)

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
    * `sensor_port: int` (returned port from ssl5k.init)
    * `expected: int` (num color -1..10)

***

## How to Install and Use SSL5k:

### **Installation:**

You can find SSL5k in our GitHub repository here: https://github.com/ShenMSTeams/3249-CaptiBytes-Submerged

You only need to download the SuperSecretLib5000.py file from there. We need one other thing for installing SSL5k, mpremote. mpremote is a command line tool that provides you with many utilities to manage the filesystem and run code on a MicroPython device. Since LEGO Spike hubs use MicroPython, this is exactly what we need.

To install mpremote on your computer, follow these steps:
https://docs.micropython.org/en/latest/reference/mpremote.html

Once you have mpremote installed, run `mpremote ls` to see the root of the Spike Hub’s filesystem. This is where we will be installing SSL5k. Run `mpremote cp ~/path/to/your/SuperSecretLib5000.py :/` to copy the SuperSecretLib5000.py file onto your Spike Hub. You can then run `mpremote cat /SuperSecretLib5000.py` to verify that the previous command worked as intended.

### **Usage:**

When you make a new project in the LEGO Spike Prime app, you can just add: 

```python
import SuperSecretLib5000 as ssl5k  # Imports the Library and sets the name to something shorter
from hub import port  # So we can set ports in `ssl5k.init()`
import runloop
``` 

to the top of the file to use SSL5k.

SSL5k has five main functions: init, forward, turn, attachment and sensors. It also has one settings value: forward_assist.

`ssl5k.forward()` has four main parameters: dist, stop, run_until and an optional **kwargs. 
* `dist` is the distance you want the bot to move in centimeters. This can also be set to a negative value to make the bot move backwards.
* `stop` is a boolean value (True/False) that controls whether or not the bot will be issued a stop command at the end of the function. This parameter is not strictly required and has a default value of False. This will be explained in more depth later.
* `run_until` is a callable (lambda) that is set to a `ssl5k.sensor()` call (explained later). It can be used to stop the motors when certain colors are detected on the field or when something is a certain distance away and when force is applied. This parameter is not strictly required and has a default value of None, meaning that sensors will not be checked for expected values.
* `**kwargs` is an optional argument that stands for “keyword arguments” and allows the user to pass any other arguments they want, such as specifying velocity and acceleration/deceleration. NOTE: You cannot specify both acceleration and deceleration since deceleration is just passed as negative acceleration.
# SuperSecretLib5000 (SSL5k)

## Table of Contents

### [Features List](https://github.com/ShenMSTeams/3249-CaptiBytes-Submerged/wiki/Library-(SuperSecretLib5000)-Docs#Current-Features)

### [Using SSL5k](https://github.com/ShenMSTeams/3249-CaptiBytes-Submerged/wiki/Library-(SuperSecretLib5000)-Docs#How-to-Install-and-Use-SSL5k)

### [Pseudocode](https://github.com/ShenMSTeams/3249-CaptiBytes-Submerged/wiki/Library-(SuperSecretLib5000)-Docs#The-Pseudocode)

***

# Current Features:

* ## Settings

  * GYRO_ASSIST - Off by default

    Controls whether or not turns are assisted by the bot’s gyro.

    Would look like this:

    ```
    Turn  
    Calculate degree error  
    Turn by negated degree error  
    ```

    Why is it off by default? - Because gyro has been unreliable.

* ## Forward

  * Args:
    * Dist: int
    * `Stop: bool

* ## Turn

  * Args:
    * Pivot_on: str (REMOVED)
    * Theta: int
    * Stop: bool

***

# How to Install and Use SSL5k:

## Installation:

You can find SSL5k in our GitHub repository here: https://github.com/ShenMSTeams/3249-CaptiBytes-Submerged

You only need to download the SuperSecretLib5000.py file there. We need one other thing for installing SSL5k, mpremote. mpremote is a command line tool that provides you with many utilities to manage the filesystem on a MicroPython device. Since LEGO Spike Hubs run MicroPython, this is exactly what we need.

To install mpremote on your computer, follow these steps:
https://docs.micropython.org/en/latest/reference/mpremote.html

Once you have mpremote installed, run `mpremote ls` to see the root of the Spike Hub’s filesystem. This is where we will be installing SSL5k. Run `mpremote cp ~/path/to/your/ SuperSecretLib5000.py :/` to copy the SuperSecretLib5000.py file onto your Spike Hub.

## Usage:

When you make a new project in the LEGO Spike Prime app, you can just add `import SuperSecretLib5000 as ssl5k` to the top of the file to use SSL5k.

SSL5k has two functions: forward movement, and a tank turn. It works just like any other module, you would put `ssl5k.forward(blah,blah)` in your code to use the forward function.

`ssl5k.forward()` has three arguments: dist, stop, and an optional **kwargs. ‘Dist’ is the distance you want the bot to move in centimeters. This can also be set to a negative value to make the bot move backwards. ‘Stop’ is a boolean value (True/False) that controls whether or not the bot will be issued a stop command at the end of the function. ‘**kwargs’ is an optional argument that stands for “keyword arguments” and allows the user to pass any other arguments they want, such as specifying velocity and acceleration/deceleration. NOTE: You cannot specify both acceleration and deceleration since deceleration is just passed as negative acceleration.

***

# The Pseudocode:

## `ssl5k.forward()`:

(There's nothing here yet..)
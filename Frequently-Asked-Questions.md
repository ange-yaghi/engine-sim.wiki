* [Where do I download The Engine Simulator?](#faq-download)
* [How do I launch The Engine Simulator?](#faq-launch)
* [How do I start and control the engine?](#faq-controls)
* [How do I shift (smoothly)?](#faq-shifting)
* [How do I change to metric units?](#faq-units)
* [Why does the engine stop when I try to put it into gear?](#faq-stall)
* [All or some engines make The Engine Simulator lag or jerk, or the sound keeps repeating. How do I fix it?](#faq-performance)
* [How do I change which engine to simulate?](#faq-change-engine)
* [The Engine Simulator crashes with an error message about one or more missing DLL files. What do I do?](#faq-dll)
* [The Engine Simulator just closes when I try to open it. How do I fix it?](#faq-error)
* [How do I create my own engines?](#faq-create-engine)
* [How do I compile my own version of The Engine Simulator?](#faq-compile)

***

### Where do I download The Engine Simulator? <a id="faq-download"></a>

From the [Releases page](https://github.com/Engine-Simulator/engine-sim-community-edition/releases).

***

### How do I launch The Engine Simulator? <a id="faq-launch"></a>

After downloading a release and extracting the zip file, go to the "bin" folder and run the file "engine-sim-app.exe".

***

### How do I start and control the engine? <a id="faq-controls"></a>

Press A on your keyboard to turn the ignition on, then hold S for a second or two to engage the starter.

Here are all the valid actions:

| Key/Input | Action |
| :---: | :---: |
| A | Toggle ignition |
| S | Hold for starter |
| D | Enable dyno |
| H | Enable RPM hold (see below for instructions) |
| G + Scroll | Change hold speed |
| F | Enter fullscreen mode |
| I | Display dyno stats in the information panel |
| Shift | Clutch (hold spacebar to slowly engage/disengage) |
| Up Arrow | Up Gear | 
| Down Arrow | Down Gear | 
| Z + Scroll | Volume |
| X + Scroll | Convolution Level |
| C + Scroll | High frequency gain |
| V + Scroll | Low frequency noise |
| B + Scroll | High frequency noise |
| N + Scroll | Simulation frequency |
| M | Increase View Layer |
| , | Decrease View Layer |
| Enter | Reload engine script |
| Escape | Exit the program |
| Q, W, E, R | Change throttle position |
| Space + Scroll | Fine throttle adjustment |
| 1, 2, 3, 4, 5 | Simulation time warp |
| Tab | Change screen |

***

### How do I shift (smoothly)? <a id="faq-shifting"></a>

Press and hold space to smooth inputs, then press and hold shift to disengage the clutch. Shift up or down using arrows up or down, then release shift while still holding space. And finally, release space.

***

### How do I change to metric units? <a id="faq-units">

Changing which units are used to display information is pretty straight-forward. Please see [this dedicated page](https://github.com/ange-yaghi/engine-sim/wiki/Changing-between-imperial-and-metric-units) for details.

***

### Why does the engine stop when I try to put it into gear? <a id="faq-stall"></a>

Not all engines were made to power vehicles, and some of them, like the Kohler ch750, are simply too weak to go into gear.

***

### All or some engines make The Engine Simulator lag or jerk, or the sound keeps repeating. How do I fix it? <a id="faq-performance"></a>

The physics and sound calculations can be very resource intensive, and not all computers are powerful enough to handle it flawlessly. You can lower the internal simulation speed to reduce the load on your system, but lowering it too much might cause the simulation to become unstable. Experiment with holding down the N key on your keyboard and scrolling up and down to increase or decrease the simulation speed.

***

### How do I change which engine to simulate? <a id="faq-change-engine"></a>

[Read this guide on how to change engines](https://github.com/ange-yaghi/engine-sim/wiki/How-to-change-engines).

***

### The Engine Simulator crashes with an error message about one or more missing DLL files. What do I do? <a id="faq-dll"></a>

Please see [this page](https://github.com/ange-yaghi/engine-sim/wiki/Missing-DLL-files) for information about missing DLL files.

***

### The Engine Simulator just closes when I try to open it. How do I fix it? <a id="faq-error"></a>

Check out [this page](https://github.com/ange-yaghi/engine-sim/wiki/How-to-read-the-error-log) to learn about reading the error log.

***

### How do I create my own engines? <a id="faq-create-engine"></a>

The process of creating new engines is described in [this article](https://github.com/ange-yaghi/engine-sim/wiki/Creating-your-own-engine).

***

### How do I compile my own version of The Engine Simulator? <a id="faq-compile"></a>

Please refer to [the readme](https://github.com/ange-yaghi/engine-sim/blob/master/README.md) for build instructions.
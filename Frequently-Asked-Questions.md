* [Where do I download The Engine Simulator?](#faq-download)
* [How do I launch The Engine Simulator?](#faq-launch)
* [How do I start and control the engine?](#faq-controls)
* [How do I shift (smoothly)?](#faq-shifting)
* [All or some engines make The Engine Simulator lag or jerk, or the sound keeps repeating. How do I fix it?](#faq-performance)
* [How do I change which engine to simulate?](#faq-change-engine)
* [The application just closes when I try to open it. How do I fix it?](#faq-error)
* [How do I compile my own version of The Engine Simulator?](#faq-compile)

***

### Where do I download The Engine Simulator? <a id="faq-download"></a>

From the [Releases page](https://github.com/ange-yaghi/engine-sim/releases).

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
| F | Enter fullscreen mode |
| Shift | Clutch (hold spacebar to slowly engage/disengage) |
| Up Arrow | Up Gear | 
| Down Arrow | Down Gear | 
| Z + Scroll | Volume |
| X + Scroll | Convolution Level |
| C + Scroll | High freq gain |
| V + Scroll | Low freq noise |
| B + Scroll | High freq noise |
| N + Scroll | Simulation freq |
| M | Increase View Layer |
| , | Decrease View Layer |
| Escape | Exit the program |
| Q, W, E, R | Change throttle position |
| 1, 2, 3, 4, 5 | Simulation time warp |
| Tab | Change screen |

***

### How do I shift (smoothly)? <a id="faq-shifting"></a>

Press and hold space to smooth inputs, then press and hold shift to disengage the clutch. Shift up or down using arrows up or down, then release shift while still holding space. And finally, release space.

***

### All or some engines make The Engine Simulator lag or jerk, or the sound keeps repeating. How do I fix it? <a id="faq-performance"></a>

The physics and sound calculations can be very resource intensive, and not all computers are powerful enough to handle it flawlessly. You can lower the internal simulation speed to reduce the load on your system, but lowering it too much might cause the simulation to become unstable. Experiment with holding down the N key on your keyboard and scrolling up and down to increase or decrease the simulation speed.

***

### How do I change which engine to simulate? <a id="faq-change-engine"></a>

There are several different engines included with The Engine Simulator, and you can find them in the folders "assets/part-library/engines" and "assets/video-scripts/454-tuning". All engines have an internal name in addition to its filename, and you need to know both to load one.

To find an engine's internal name, simply open its file in a text editor like Notepad, and find the section that looks like this:

```Java
public node video_engine_454_04 {
    alias output __out: engine;

    wires wires()

    engine engine(
        name: "Chev. 454 V8",
```

It might not look _exactly_ the same in your file, but will always be the "public node" with the words "engine engine" inside it. In this example, the engine's internal name is "video_engine_454_04".

Now that you have both the engine file name and internal name, go back to the "assets" folder and open the file "test.mr" in your text editor. It is going to look something like this:

```Java
import "engine_sim.mr"
import "part-library/part_library.mr"
import "video-scripts/454-tuning/engine_04.mr"

set_engine(
    engine: kohler_ch750()
)
```

What you need to do is add another "import" with the path and name of your engine file, after the three that are already in there. So if your engine file is in the "part-library/engines" folder and is called "my_engine.mr", you would add:

```Java
import "part-library/engines/my_engine.mr"
```

The final step is to actually tell The Engine Simulator to use your engine, by replacing the text that comes after `engine:` at the bottom of the file. This is where you put your engine's internal name, followed by two parenthesis. For instance: If you wanted to use the 454 v8 engine shown in Ange's first YouTube video about The Engine Simulator, since that engine is already imported (see line 3), simply change the `engine:` line like so:

```Java
set_engine(
    engine: video_engine_454_04()
)
```

Save and close test.mr, and launch The Engine Simulator again.

***

### The application just closes when I try to open it. How do I fix it? <a id="faq-error"></a>

You probably made a mistake when editing one of the files. Open the "bin/error_log.log" file in a text editor to see if there are any error messages. They will tell you which file and what line contains the mistake. For instance, if the error message starts with `test(6)`, then you have an error in test.mr on line 6.

***

### How do I compile my own version of The Engine Simulator? <a id="faq-compile"></a>

Please refer to [the readme](https://github.com/ange-yaghi/engine-sim/blob/master/README.md) for build instructions.
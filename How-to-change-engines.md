[![How to Change Engines](https://img.youtube.com/vi/0uEAuJ5BjGY/0.jpg)](https://www.youtube.com/watch?v=0uEAuJ5BjGY)

👆 Click for YouTube video, or keep reading.

***

There are several different engines included with The Engine Simulator, and you can find them in the folder "assets/engines". All engines have a "node name" in addition to their filename, and you need to know both to load one.

To find an engine's node name, simply open its file in a text editor like Notepad, and find the section that looks like this:

```Java
public node audi_i5_2_2L {
    alias output __out: engine;

    wires wires()

    engine engine(
```

It might not look _exactly_ the same in your file, but will always be the "public node" with the words "engine engine" inside it. In this example, the engine's node name is "audi_i5_2_2L".

Now that you have both the engine file name and node name, go back to the "assets" folder and open the file "main.mr" in your text editor. It is going to look something like this:

```Java
import "engine_sim.mr"
import "themes/default.mr"
import "engines/atg-video-2/01_subaru_ej25_eh.mr"

use_default_theme()
main()
```

What you need to do is add another "import" with the path and name of your engine file, after the three that are already in there. So if your engine file is in the "engines/audi" folder and is called "i5.mr", you would add:

```Java
import "engines/audi/i5.mr"
```

The final step is to actually tell The Engine Simulator to use your engine, by replacing the text `main()` with `set_engine()` at the bottom of the file, and placing your engine's node name between the parenthesis, followed by another two parenthesis:

```Java
set_engine(
    audi_i5_2_2L()
)
```

Save and close main.mr, and launch The Engine Simulator again.

**Note:** If an engine file has a node named "main", like the default Subaru EJ25, you should always use that instead of `set_engine()`.
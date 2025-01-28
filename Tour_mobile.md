# Tour of the mobile app

The app looks like

![iOS](https://github.com/pneumaticdeath/GooeyLife/blob/main/Documentation/images/iOS_Screen.png?raw=true)
![Android](https://github.com/pneumaticdeath/GooeyLife/blob/main/Documentation/images/Android_Running.png?raw=true)

There is a hamburger menu on the upper left, and it lets you control the simulation.
![Menu](https://github.com/pneumaticdeath/GooeyLife/blob/main/Documentation/images/Android_Screen.png?raw=true)

* **File** To load a save your own pattersn, control the displayed tabs, or get info about a loaded pattern.
* **Sim** To control some aspects of the simulation and display
* **Examples** To load some interesting example patterns. Careful, some can be quite large.

Somewhat hidden by the hamburger menu is the pattern tabs.  You can have multiple simulations running at once, but don't go crazy.  Most mobile devices can't handle more than a few simultaneous simulations)

The control bar looks like:
![Control Bar](https://github.com/pneumaticdeath/GooeyLife/blob/main/Documentation/images/Android_ControlBar.png?raw=true)

There are controls to step backward (if there is history avaialble), run the simulation, step the simulation forward by a single generation,
Change the shape of cells on the display, and speed up or slow down the running simulation.

Nothing will do much interesting at this point, because there are no living cells.  Let's change that.
It should be in **Ediiting** mode already, but in case it isn't, select **Sim**->**Edit Mode**. 
Now click somewhere on the screen to make a living cell.  You can play with this, but try making this pattern:

![Simple Pattern](https://github.com/pneumaticdeath/GooeyLife/blob/main/Documentation/images/Simple_Pattern.png?raw=true)

and then press the single step button 
![Single Step](https://github.com/pneumaticdeath/GooeyLife/blob/main/Documentation/images/Single_Step.png?raw=true). 
and it will evolve into

![Simple First Generation](https://github.com/pneumaticdeath/GooeyLife/blob/main/Documentation/images/Simple_First_Gen.png?raw=true)

Now feel free to press the Run button ![Run](https://github.com/pneumaticdeath/GooeyLife/blob/main/Documentation/images/Run_Button.png?raw=true) and watch it evolve.  If you haven't
disabled Auto-Zoom, it should automatically zoom out to keep the whole pattern in the window.

After about 190 generations you can stop it by pressing the Run button again (though now it will be labeled with a
**Pause** symbol).  It'll reach a stable (though not static) pattern:

![Simple Stable Pattern](https://github.com/pneumaticdeath/GooeyLife/blob/main/Documentation/images/Simple_Stable.png?raw=true)

Most patterns will eventually reach a point where they go into a simple repeating pattern (like the
*Blinkers* of 3 cells that flip back and forth), a completely static pattern like the blocks of 4,
or may even die out entirely. But that's not always the case...

Try loading the **Glider** example going to **Example**->**Simple**->**Glider** in the menus. It'll look like 

![Glider](https://github.com/pneumaticdeath/GooeyLife/blob/main/Documentation/images/Glider.png?raw=true)

Just like the icon of the program if you switch to "Circle" shapes. It's a  deceptively simple pattern,
but it turns out to be one of the most important patterns around.  Click **Run** again, and you'll
notice it starts to walk or _glide_ off toward the lower right side of the screen. You can use
**Edit Mode** to add a blinker or block to prove that it's moving.  You can also turn off **Auto-Zoom**
and watch it walk right off the screen.

While it's no longer visible, it's still there. The grid on which the cells live is effectively infinite.
(Actually 2^64 by 2^64 is the limit, but that's almost impossible to reach.)

You can stop the simulation and *drag* the glider back onto the screen, or turn auto-zoom back
on, or select **Sim**->**Zoom to fit** to bring it back onto the screen.

You can play with the cell shapes if you like, but the only other control is the _Speed_ control.  Bring
up the **Example**->**Simple**->**Blinker** example, turn auto-zoom back on (if it's off) and then click
**Run**.  Slide the speed control to the right (or tap the *slower* button) and it will get slower, or 
drag the slider to the left (or tap the *faster* button) to make it faster.

The range of possible updates is 1 generation/second on the right, to a little less than 70 generations/second
on the left.

Note: While it's possible to calculate almost 70 generations/second on simple patterns, the display refresh is
limited to 60hz by default because of limitations with the graphics framework.  Also, while you can ask
the system to calculate 67 generations/second, most complex patterns will max out available processor
power at much slower speeds, and if you ask too much of the processor, it may impact your battery life.  
Check out the **Target GPS** and **Actual GPS** display in the lower part of the display if you to know
what you're asking, and what you're getting.

Now let's explore more of the [Examples](Examples_mobile)
# Welcome to Running 0.03 wiki!

Very basic Android app to monitor running activities.

## Features:
1. start, stop, pause and resume a chronometer during running activity.
2. monitor speed, average speed and distance using GPS.
3. enable/disable GPS monitoring.
4. user can select to show speed or peace.

## How it works

The app starts with the Start screen that has only one button: 

* Start button, if GPS is enabled;
* Enable GPS button, if GPS is disabled.

The app has a menu where you can:

    * show an about page;
    * choose to show speed or peace during running activity.

If GPS is disable the Enable GPS button appear. Pressing the button the user can enable GPS.
Once GPS is enabled the Start button appear and User can start a running session. If GPS signal is not acquired and user starts a running session a warning message will appear.
Once a running session is started a Running screen with a chronometer appear. You can stop the clock pressing Stop or Pause buttons. If You press Pause the clock is paused and the Resume button appear in place of the Pause one. You can resume the clock pressing the Resume Button, in this case the Pause button will appear again. You can stop the clock pressing the Stop button.

During running activity, if GPS is enable, the screen shows also speed (or peace), average speed (or average peace) and distance. If you press pause or resume this monitoring is paused or resumed.

When you press stop the running activity is completed and the Start screen appear again with a summary with the following information:

    * duration of workout;
    * distance traveled;
    * average speed (or peace);

You can press Start button again to start a new workout.

## Download Source Code
You can [Download Source Code](https://github.com/sasadangelo/Running/releases/tag/0.0.2).
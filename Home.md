# Welcome to Running 0.03 wiki!

Very basic Android app to monitor running activities.

## Features:
1. Start, stop, pause and resume a chronometer during running activity.
2. Monitor speed (or peace), average speed (or average peace) and distance using GPS.
3. Enable/disable GPS monitoring using android system setting.
4. Configure tracking of speed (in Km/h) or peace (in minute per Km).

## How it works

The app starts with the Start screen that has only one button: 

* Start button, if GPS is enabled;
* Enable GPS button, if GPS is disabled.

The app has a menu where you can:

* show an about page;
* choose to show speed or peace during running activity.

If GPS is disable the Enable GPS button appear and pressing it the user can enable GPS.
Once GPS is enabled the Start button appear and User can start a running session. If GPS signal is not acquired and user starts a running session a warning message will appear.
Once a running session is started a Running screen with a chronometer appear. You can stop the clock pressing Stop button or pause/resume it using the Pause/Resume buttons.

During running activity, if GPS is enable and the signal acquired the screen shows also speed (or peace), average speed (or average peace) and distance.

When you press stop the running activity is completed and the Start screen appear again with a summary with the following information:

* duration of workout;
* distance traveled;
* average speed (or peace);

You can press Start button again to start a new workout.

## Download Source Code
You can [Download Source Code](https://github.com/sasadangelo/Running/releases).
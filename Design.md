# Design

In this page I am going to show you the design principles of Running app. Before to start let me introduce few basic concepts.

**Activities:** is the [Activity concept in Android](http://developer.android.com/guide/components/activities.html). An Activity is an application component that provides a screen with which users can interact in order to do something, such as dial the phone, take a photo, send an email, or view a map. Each activity is given a window in which to draw its user interface. The window typically fills the screen, but may be smaller than the screen and float on top of other windows. At the moment we have only two activities: Start and Running; the former is the main one.

**Commands:** are actions that user does to have a specific behavior. At the moment we have only four commands: start, stop, pause and resume.

**Resources:** are devices that can be monitored. Examples of resources are:

    * GPS, that provide the location of the user at a specific time;
    * Timer, that provide information about time.

The Running app uses these resources for the monitor activities, for example, the Timer is used to monitor the duration of the workout and the GPS to monitor speed (or peace), average speed (or average peace) and distance.

## Activity Diagram

The way Activity and Commands interacts can be represented with a State Diagram.

![State Diagram](https://dl.dropboxusercontent.com/u/5465842/Run4FunWiki/Running-Activity-Diagram.jpg)

As you can see the application starts with the Start activity. When the user press the Start button the Running activity is started where all the running parameters are monitored (distance, speed (or peace) and average speed (average peace). This monitoring can be paused with Pause command and resumed with Resume command. When the workout completes the user press stop and monitoring is stopped.

## Resource Management

As said above a resource is a device that can be monitored (i.e. GPS, Timer). Usually this device works with interrupt mechanism. For example, once the Timer is initialized it calls periodically a callback. The same occurs for GPS. In this case there should be a mechanism to update Activities whenever an interrupts occur. In order to do that I decided to use the [Observer Pattern](https://sourcemaking.com/design_patterns/observer).

![Resource Management with Observer Pattern](https://dl.dropboxusercontent.com/u/5465842/Run4FunWiki/Resource-Class-Diagram.jpg)

### GPS

GPS in our app is a resource. Before I introduce how GPS is managed by the app I suggest to read [How GPS works](http://www.pocketgpsworld.com/howgpsworks.php) and the [Android Location Strategies](http://developer.android.com/guide/topics/location/strategies.html) to have a deep understand of it.

In our running app GPS is managed by the class GPSResource that extends Resource. As for several resources in our app the class is [Singleton](https://sourcemaking.com/design_patterns/singleton) in order to have only one instance of this class that it is easily accessible in whatever point of our app without use class fields or local variables.

![GPSResource class diagram](https://dl.dropboxusercontent.com/u/5465842/Run4FunWiki/GPSResource-Resource-Class-Diagram.png)
## Download Source Code
Now that you know the design principles behind Running you can [Download Source Code](https://github.com/sasadangelo/Running/releases/tag/0.0.2) to analyze it.
# Before you read

The following links will give you an introduction to several concepts used in this design document:

[Design Patterns](https://sourcemaking.com/design_patterns)

This link will provide an introduction to Design Patterns that are solution to commonly occurring problems in software design. In particular, I suggest to get familiar with [Singleton](https://sourcemaking.com/design_patterns/singleton), [Observer](https://sourcemaking.com/design_patterns/observer) and [Command](https://sourcemaking.com/design_patterns/command) patterns.

[Unified Modeling Language](https://it.wikipedia.org/wiki/Unified_Modeling_Language)

If you do not know what Unified Modeling Language is, I suggest to give a look to this link to get familiar with the diagrams reported in this design document. It's not necessary you become an expert in this field, you only need to understand what class and activity diagrams are in order to better understand the diagrams reported in this document.

# Design

In this page I am going to show you the design principles of Running app. Before to start let me introduce few basic concepts.

**Activities:** is the [Activity concept in Android](http://developer.android.com/guide/components/activities.html). An Activity is an application component that provides a screen with which users can interact in order to do something, such as dial the phone, take a photo, send an email, or view a map. Each activity is given a window in which to draw its user interface. The window typically fills the screen, but may be smaller than the screen and float on top of other windows. At the moment we have only two activities: Start and Running; the former is the main one.

**Commands:** are actions that user does to have a specific behavior. At the moment we have only four commands: start, stop, pause, resume and enable gps.

**Resources:** are devices that can be monitored. Examples of resources are:

* GPS, that provide the location of the user at a specific time;
* Timer, that provide information about time.

The Running app uses these resources to monitor activities. For example, the Timer is used to monitor the duration of the workout and the GPS to monitor speed (or peace), average speed (or average peace) and distance.

## Activity Diagram

The way Activity and Commands interacts can be represented with a State Diagram.

![State Diagram](https://dl.dropboxusercontent.com/u/5465842/Run4FunWiki/Running-Activity-Diagram.jpg)

As you can see the application starts with the Start activity. When the user press the Start button the Running activity is started where all the running parameters are monitored: distance, speed (or peace) and average speed (or average peace). This monitoring can be paused with Pause command and resumed with Resume command. When the workout completes the monitoring can be completed pressing the Stop button.

## Resource Management

As said above a resource is a device that can be monitored (i.e. GPS, Timer). Usually this device works with interrupt mechanism. For example, once the Timer is initialized it calls periodically a callback to update a global variable that keep track of the time. The same occurs for GPS. In this case there should be a mechanism to update Activities whenever an interrupts occur. In order to do that I decided to use the [Observer Pattern](https://sourcemaking.com/design_patterns/observer).

![Resource Management with Observer Pattern](https://dl.dropboxusercontent.com/u/5465842/Run4FunWiki/Resource-Class-Diagram.jpg)

### GPS

GPS in our app is a resource. Before I introduce how GPS is managed by the app I suggest to read [How GPS works](http://www.pocketgpsworld.com/howgpsworks.php) and the [Android Location Strategies](http://developer.android.com/guide/topics/location/strategies.html) to have a deep understand of it. It's also important to remember that to have GPS work properly on Android the following line must be added to AndroindManifest.xml:

    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />

In our running app GPS is managed by the class GPSResource that extends Resource. As for several resources in our app the class is a [Singleton](https://sourcemaking.com/design_patterns/singleton).

![GPSResource class diagram](https://dl.dropboxusercontent.com/u/5465842/Run4FunWiki/GPSResource-Resource-Class-Diagram.png)

The GPSResource class has a LocationListener associated to it that implements an interface with callback used to react to GPS events. The methods provided by the listener are the following:

* **onLocationChanged**, called whenever a GPS location is acquired. A location is basically a couple composed by (latitude, longitude) that give the position on the earth. On this [website](http://www.mapsofworld.com/lat_long/italy-lat-long.html), for example, you can see latitude and longitude for several Italian cities. In addition to latitude and longitude the GPS provide also additional info like accuracy, altitude and so on. For our app the most important attribute is the accuracy that should be always less than 10 meters to be acceptable.
* **onProviderDisabled**, called when user disable the GPS from android system preferences.
* **onProviderEnabled**, called when user enable the GPS from android system preferences.
* **onStatusChanged**, called when GPS status change. We are only interested to detect when GPS is Out of 
Service or temporary unavailable.

Whenever these methods are called they always update the Observers calling the setState method. In this way the user interface will change accordingly to the info coming from GPS.

Let's define GPS Fix as the position retrieved by GPS. When GPS detects the first fix the field gpsFixAcquired is set to true in order to indicate that GPS signal is available. In order to consider the GPS signal is acceptable it's important that accuracy is less than 10 meters. If GPS signal is lost the onStatusChanged is called and the field gpsFixAcquired  is set again to false.

Once the GPS location is acquired and considered acceptable it is used to calculate:

* _distance_
* _speed or peace_
* _average speed (or peace)_

To do that the RunningActivity class keep track of the following information:

* _previous location_, initially set to null;
* _total distance_, initially set to 0;
* _average speed (or peace)_, initially set to 0;

whenever a new location is acquired the RunningActivity class do the following:

* calculate _distance from previous location_ using Android API;
* calculate _time passed from previous location acquisition_ using Android API;
* calculate _time passed from start of running session_ using Android API;
* _total distance_ = _total distance_ + _distance from previous location_;
* _speed_ = _distance from previous location_/_time passed from previous location acquisition_;
* _average speed_ = _total distance_/_time passed from start of running session_.

Depending on preferences chosen by the user, the speed can be displayed as speed or peace. The formula is very easy:

* _peace_=60/_speed_

## Download Source Code
Now that you know the design principles behind Running you can [Download Source Code](https://github.com/sasadangelo/Running/releases) to analyze it.
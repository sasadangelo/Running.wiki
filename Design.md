# Design

In this page I am going to show you the design principles of Running app. Before to start let me introduce few basic concept.

**Activity:** is the screen visible in the app. At the moment we have only two activities: Start and Running. Start activity is the main screen

**Commands:** are actions that user issue to have a specific behavior. At the moment we have only four commands: start, stop, pause and resume.

## Activity Diagram

The way Activity and Commands interacts can be represented with a State Diagram.

IMAGE

As you can see the application starts with the Start activity. When the user press the Start button the Running activity is started where all the running parameters are monitored (distance, speed (or peace) and average speed (average peace). This monitoring can be paused with Pause command and resumed with Resume command. When the workout completes the user press stop and monitoring is stopped.


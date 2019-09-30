Welcome to the MC-group2 wiki!

2019/09/30 Meeting Summary<br/>
**discussed detail functions about out app features**<br/>
1] usage tracking (+blocking) : tracks usage time of applications.
manually setting up the time<br/>
start time dependent upon ( # of todo list + a + sum of time left until each task + priority(expected time usage)  of each task )

2] gps tracking ( only within SNU campus)<br/>
only record/set start time of each location<br/>
calculate estimated time of arrival based on distance => if the user does not move around anticipated time, alarm goes off => detect user location at start time of each location, if the user makes on time, point + , or send notification saying ‘you missed ~~~~’

3] homework mode<br/>
can be turned on/off manually ( no automatic turn on )<br/>
blocks all the apps in user-set list.<br/>
checks if the user is awake at regular time interval<br/>
how to detect where the user is awake or not<br/>
=>checks screen unlock<br/>
=>checks if the user moved ( flipped? ) the phone by motion detector<br/>

**list of permissions we need for our app**
1. usage access
2. geographical location
3. device information

**Coding Convention**
1. What android version are we going to use?
2. Tracker to track down api versions
3. Different feature -> different branch
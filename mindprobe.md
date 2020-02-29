# Mindprobe usage
_notes on usage and configuration for the mindprobe app_
## Installation and Running
#### Mac
Running the app directly did not work for me. However, unpacking the app file allowed me to run `JavaApplicationStub` script which launched the app. 
#### Linux
mindprobe can be run from the mindprobe.zip folder with the command `java -jar mindprobe.jar`.

## Sending commands
##### step 1
send a fakestart command. make sure that either you have a wireless connection or have the robot on blocks. it will start driving otherwise.
NOTE: it would be very nice to setup a "free roam" mode for the robot where it had no predefined commands.
##### step 2
enable the controllers for the actions you want (ie motor, arm, etc) this allows you to send commands.
##### step 3
set a position using the request position percentage commands for the various controllers.
##Playing with GoogleCalendarAPI

####Android device - Samsung Galaxy Tab A

##### Connecting the Tab to Android Studio
1. Getting developer access - Settings>About Device>Build number. Tap Build number a few times. You will see a notification - "You are X taps away from being a developer." Keep tapping to get Developer access. (The process is faster if you chant 'Don't be evil', and howl at the full moon.) 
2. Go to Settings>System>Developer Options, and turn on USB debugging.
3. Connect the device to the computer (a Mac in this case). Agree to the MAC address yadda yadda. Select the device while choosing deployment target during Run.

##### Notes
1. Was trying to call the Google Calendar API, using the Nexus 5X API in the emulator. It needed Google Services updated - was not able to get it working on the virtual device. Works on the Tab.

2. Turns out some Android devices do not like 5GHz wifi networks. We need to have a 2.4GHz wifi around.

3. The initial and second commit - library code mostly, available from Google Developers. Check out the https://www.udacity.com/courses/android too. 

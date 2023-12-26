### What is the difference between the basic and advanced versions?

The basic version is a simplified and bare-bones implementation of asteroid avoidance, waypoints, compass, autopilot, and approach using approachable build methods. Basic is intended for people that are just beginning their starbase journey. The advanced version is built for experienced shipwrights. It comes with extra, more advanced components like the memsocket and fancy building techniques like hidden bolting that generally make it a bit more finicky to set up. The advanced version comes with extra features like anti-drift, galactic alignment, weapons control, asteroid scanning, some generic state management, and relative ship vectors/inertial navigation.

### Where are my coordinates? I can't find the panel!

Coordinates are able to be hidden so that you can play without showing them (for streamers and the like) If you cannot see them, try pressing the the POS button on the basic NavSuite (renamed coords on the advanced chair) If you would like to hide your coords at any point, just press on the text panel and the button will pop over them.

![Coords are under this button](https://github.com/Thaccus/Starbase-Nav-Suite/blob/main/Media/CoordsUnderHere.jpg)

### How do I edit a waypoint?
Select the WP you want to edit with the -- and ++ keys on the left panel, then load it with the big blue button above --++. Once it has loaded, press the GET button and open up the progress bar names EDIT with your U-Tool. Change the values to what you want in your waypoint and then close the U-Tool and hit SET.

As a bonus, you can also pass your waypoints around as strings to friends. When you load a waypoint, you can pull its string out of the :WIC field in the Get button. If you want to put a sting into a ship, navigate to the waypoint you want to overwrite, open up the Set button with your U-tool, paste the string into the :WEC field, and then press Set. Note that  you still have to load the waypoint if you want to use it. I didn't have room in the chip to automate that part.

![WP Editing](https://raw.githubusercontent.com/Thaccus/Starbase-Nav-Suite/main/Media/Wiki_WPImp_Exp.png)

### I don't want to redo my binds! Can you make a version that uses MY binds?
 
 For a long time the answer was: No, join my religion. Through happy happenstance, it is superior to not control the LeverState directly. As such the NavSuite now comes as default binds AND can use any bind regime you like. If you would like to use custom binds, be sure to rename :FcuForward on line 3 of the GenericStates chip to whatever you renamed your levers to. The ship needs to check the state of the lever to resume your previous cruise speed after automated actions.

![Rename these to your bind regime equivalents](https://raw.githubusercontent.com/Thaccus/Starbase-Nav-Suite/main/Media/GenericsBindsRename.jpg)

### Where are the DTW, Dest, Deltas, Heading panel from Archaegeo's waypointing system?

Deltas and heading were not included as yolol chips because we use compass' three vector unit matrix to handle most orientation matters and extra chips increase the total footprint and mass cost. DTW and Dest still exist even though they are not currently displayed. You can access them by naming a text panel DTW or Dest.

### My auto pilot is dumb and won't align! How do I tune it to be smarter?
 
[Check out the relevant section in the installation page.](https://github.com/Thaccus/Starbase-Nav-Suite/wiki/Installation-(Looking-for-contributors)#autopilot)

### Help! My ship keeps going forward on its own when I let go of backward!

Hold the back lever until it reaches full backward. Alternatively, turn on cruise and then back the speed down. Either way you are setting :CF to 0, which you could also do manually. The way the autopilot creates human priority input has several side effects. One of which is that the centering value (:CF for the forward stick) of sticks needs to be set to speeds you want to go in autopilot and needs to store that value in :FS for use in restoring automated cruise after things like avoidance (since it can't work if cruise is on, due to that being tied to the stick's centering speed). The current plan is to reset the automated cruise storage when you either full-stop(via FcuBackward 100) or turn on cruise. In theory you could also bind the key you use to brake to a progress bar named FS(they set to 0 when activated), but that means you could never adjust speed down. A more elegant solution is available in the advanced NavSuite that detects human input to control levers.

### Help! My ship stops after an avoidance and doesn't resume automated flight!

Make sure that your HID is not wired across both relays. The side closest to the switches should not be connected to your ship's network. I have colored the side that should remain on its own network orange. The side opposite the switches should be wired into your ship, but not across to the switched side. You can check to see that it is properly disconnected by looking at the orange side memory chip with your U-tool. It shouldn't have the usual even spam on the right panel if it is set up correctly.

This part is automatically attached as part of the lever cluster in the new cockpit. If you are having this issue, consider updating to a newer version of the NavSuite.

![Correct and Incorrect HID wiring](https://github.com/Thaccus/Starbase-Nav-Suite/blob/main/Media/HIDYesNo.png)


### Can I place the receivers in a different way?
So long as they still form a right angle, you could in theory place the receivers any way you like. In the compass_orient chip there is documentation for changing the code to do the two most common orientations with are upward facing L: |,,,,,,,, and downward facing L: |'''''''' with the front of the ship facing -> toward the single receiver direction. If you want any other orientation I'd be happy to help you sort through the math. These two are just the most common requests so I figured that including them in the chip made this all more approachable for the mathematically disinclined.

### I can't get something I made to work in combination with your system. What am I doing wrong?
 
 Integration hell is real and you have just stepped into it. Welcome :) I have provided a list of all global variables and what they are used for in [UsedGlobalVars.txt](https://github.com/Thaccus/Starbase-Nav-Suite/blob/main/UsedGlobalVars.txt) Ensure that you are not overlapping unintentionally, then trace each variable you intentionally overlap through the chips to understand them.

### Can you explain how a certain chip works?

 Yes, contact me. Details on read me in Main.

### Where quad ISAN?
 
  This system was meant to be approachable for people just getting into the game with little to no shipwrighting or coding chops. At one point I had plans to make a quad version, but monos are more accurate under the relevant conditions and the extra mass just isn't my cup of tea for a less accurate product when stationary. If you'd like to play with making a quad integration, I'd recommend using Fryke's IPSA:
https://github.com/Tmktahu/IPS/tree/main/IPSA

### I don't want to put all this in a ship, can you just make me one?

  [Here](https://github.com/Thaccus/Starbase-Nav-Suite/tree/main/Ships) are a few integration lab shuttles that I built in testing that show everything on and working. If you want something more, I sell a ~300 crate long range mining ship with all of these things in it [here.](https://sb-creators.org/makers/Thaccus/ship/DAMk5P) It isn't free, but it is cheap and that is to ensure that a newbie doesn't pick it up without a bit of gameplay under their belt. I like to think you get what you pay for even outside the NavSuite implementation. I also make a larger 1184 crate plasma-based mining ship with C-key controlled mining turrets. However, that ship is significantly more high end and is generally an "upon request" thing.
### What is the difference between the basic and advanced versions?

The basic version is a simplified and bare-bones implementation of asteroid avoidance, waypoints, compass, autopilot, and approach using approachable build methods. Basic is intended for people that are just beginning their starbase journey. The advanced version is built for experienced shipwrights. It comes with extra, more advanced components like the memsocket and fancy building techniques like hidden bolting that generally make it a bit more finicky to set up. The advanced version comes with extra features like anti-drift, galactic alignment, weapons control, asteroid scanning, some generic state management, and relative ship vectors/inertial navigation.

### Where are my coordinates? I can't find the panel!

Coordinates are able to be hidden so that you can play without showing them (for streamers and the like) If you cannot see them, try pressing the the POS button on the basic NavSuite (renamed coords on the advanced chair) If you would like to hide your coords at any point, just press on the text panel and the button will pop over them.

![Coords are under this button](https://github.com/Thaccus/Starbase-Nav-Suite/blob/main/Media/CoordsUnderHere.jpg)

### I don't want to redo my binds! Can you make a version that uses MY binds?
 
 For a long time the answer was: No, join my religion. Through happy happenstance, it is superior to not control the LeverState directly. As such the NavSuite now comes as default binds AND can use any bind regime you like. I like using c-Key for turret shenanigans/strafing and I don't want other things playing with FcuRotationalPitch/Yaw, so I don't use standard binds. If you would like to also use custom binds, be sure to rename :FcuForward and :FcuBackward on lines 2-3 of the GenericStates chip. They need to check the state of the levers to cancel cruise when you slam the breaks and to resume your previous speed after you avoid an asteroid.

![Rename these to your bind regime equivalents](https://raw.githubusercontent.com/Thaccus/Starbase-Nav-Suite/main/Media/GenericsBindsRename.jpg)

### Where are the DTW, Dest, Deltas, Heading panel from Archaegeo's waypointing system?

Deltas and heading were not included as yolol chips because we use compass' three vector unit matrix to handle most orientation matters and extra chips increase the total footprint and mass cost. DTW and Dest still exist even though they are not currently displayed. You can access them by naming a text panel DTW or Dest.

### My auto pilot is dumb and won't align! How do I tune it to be smarter?
 
 There are eight tune-ables: PT(pitch target), YT(yaw target), RT(roll target), L(aiming precision), chill(wait time), EP(Error percentage), ED(Error Distance), ET(End Target). Ideally you want PT and YT to be a value that will turn you ~30 degrees on an instant input. They will be multiplied by how close you are to proper alignment and if they aren't large enough you may never reach your desired aiming precision. If you have recenter at 100 and pt/yt100 aren't enough(big ship/low thrust problems), you may have to settle for lowering the recenter value on your levers. Values of 50/33/25/20/10/5 will extend the burn but you will need to wait for them to end(see chill). Roll just does minor error correction so small degrees of turning on an instant input is more than enough(a value of 1 was plenty for my small testbed). L Determines the level of accuracy the heading must be for nav to start moving. L values that are too small may never be reached depending on how small a movement you can get out of your thruster tuning. Chill is an important factor for ship operation. **It is important that the ship come to a full rotational stop before asking it where it is going again.** ISAN is most accurate when still and you are likely trying to point at something far away. If your ship is large, increase chill until there is at least .4s of stopped rotation between each alignment burn. I know the waiting hurts, but trust me that it is faster and more accurate to have a bit of chill. EP and ED don't need much attention. EP is the percentage off course(+ED) that triggers a re-orientation. ED is a flat addition to how off course one must be before triggering a re-orient. ET is how far away the ship can be from the exact coordinate to turn off autopilot. Think of ET like a balloon you are trying to pop with your ship dart. Making it smaller is only as good as how well you aim(L) and any smaller will lead to retries.

![Tuneables underlined in yellow](https://raw.githubusercontent.com/Thaccus/Starbase-Nav-Suite/main/Media/Tuneables.jpg)

### Help! My ship keeps going forward on its own when I let go of backward!

Hold the back lever until it reaches full backward. Alternatively, turn on cruise and then back the speed down. Either way you are setting :CF to 0, which you could also do manually. The way the autopilot creates human priority input has several side effects. One of which is that the centering value (:CF for the forward stick) of sticks needs to be set to speeds you want to go in autopilot and needs to store that value in :FS for use in restoring automated cruise after things like avoidance (since it can't work if cruise is on, due to that being tied to the stick's centering speed). The current plan is to reset the automated cruise storage when you either full-stop(via FcuBackward 100) or turn on cruise. In theory you could also bind the key you use to brake to a progress bar named FS(they set to 0 when activated), but that means you could never adjust speed down. A more elegant solution is available in the advanced NavSuite that detects human input to control levers.

### Help! My ship stops after an avoidance and doesn't resume automated flight!

Make sure that your HID is not wired across both relays. The side closest to the switches should not be connected to your ship's network. I have colored the side that should remain on its own network orange. The side opposite the switches should be wired into your ship, but not across to the switched side.
![Correct and Incorrect HID wiring](https://github.com/Thaccus/Starbase-Nav-Suite/blob/main/Media/HIDYesNo.png)


### I can't get X to work in combination with your system. What am I doing wrong?
 
 Integration hell is real and you have just stepped into it. Welcome :) I have provided a list of all global variables and what they are used for in [UsedGlobalVars.txt](https://github.com/Thaccus/Starbase-Nav-Suite/blob/main/UsedGlobalVars.txt) Ensure you are not overlapping unintentionally, then trace each variable you intentionally overlap through the chips to understand them.

### Can you explain how X chip works?

 Yes, contact me. Details on read me in Main.

### Where quad ISAN?
 
  This system was meant to be approachable for people just getting into the game with little to no shipwrighting or coding chops. At one point I had plans to make a quad version, but monos are more accurate under the relevant conditions and the extra mass just isn't my cup of tea for a less accurate product when stationary. If you'd like to play with making a quad integration, I'd recommend using Fryke's IPSA:
https://github.com/Tmktahu/IPS/tree/main/IPSA

### I don't want to put all this in a ship, can you just make me one?

  [Here](https://github.com/Thaccus/Starbase-Nav-Suite/tree/main/Ships) are a few integration lab shuttles that I built in testing that show everything on and working. If you want something more, I sell a low/medium capacity long range mining ship with all of these things in it [here.](https://sb-creators.org/makers/Thaccus/ship/DAMk5P) It isn't free, but it is cheap and that is to ensure that a newbie doesn't pick it up without a bit of gameplay under their belt. I like to think you get what you pay for even outside the NavSuite implementation.
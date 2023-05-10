Initial Page

### Saving and loading waypoints

Press ++ and -- (labeled 1) until you get the right waypoint slot (labeled #) hit save to store the coordinates to the slot or hit load(labeled 2) to put the coordinates that are already in the slot into the compass.

![Bottons](https://github.com/Thaccus/Starbase-Nav-Suite/blob/main/Media/WpButtonsAnnotated.jpg)

To autopilot there, press the NAV button seen below. Be aware that autopilot must be tuned before it can be used. See [here](https://github.com/Thaccus/Starbase-Nav-Suite/wiki/F.A.Q.#my-auto-pilot-is-dumb-and-wont-align-how-do-i-tune-it-to-be-smarter) for a quick guide on how to do that.

![More buttons](https://github.com/Thaccus/Starbase-Nav-Suite/blob/main/Media/PressToAutopilot.jpg)

### Using the waypoint edit feature.

Any time you load a waypoint in the advanced NavSuite, you can edit and re-save it via the EDIT progress bar. To use it, load a waypoint(wait for the loading message to finish) and press the Get button, then look at the EDIT progress bar and open your universal tool(U key by default) you can rename the Waypoint by changing the value of the EDIT field, and the coordinates by changing the X, Y, and Z fields below. When you are done with your edits, press the set button to save your changes to the currently selected database entry. Note that you must re-load the waypoint for your changes to take effect.

![Waypoint Editing](https://github.com/Thaccus/Starbase-Nav-Suite/blob/main/Media/Wiki_WPImp_Exp.png)

### Using the waypoint copy/paste feature.

Passing waypoints to your friends is easier than ever with the waypoint string copy/paste functions. To get a copy of a waypoint, load the waypoint and then press the Get button. After you press the Get button, you can look at the button and open your universal tool to see a string in the WIC field. That string represents your currently loaded waypoint. You can then pass this to your friend via whatever comms system you wish to use or even in-game chat if you turn on the enable selection in message function. To put this string into your system, go to a whatever waypoint slot you would like to overwrite, open the Set button with your universal tool and paste it into the WEC field. When you press set, the string will be copied to your currently selected waypoint and be ready to load. Below are the locations of each button on the advanced suite dashboard.

![Waypoint Copying To String](https://github.com/Thaccus/Starbase-Nav-Suite/blob/main/Media/WPEdit2.png)
![Using a Waypoint String](https://github.com/Thaccus/Starbase-Nav-Suite/blob/main/Media/WPEdit3.png)

### Inertial Navigation

If we know our relative orientation and relative translation at any given moment, then we can define an arbitrary origin and build a coordinate system out of that data. The Inertial navigation system does just that. It takes in gyro and LDTS data and tracks your ship on a coordinate grid relative to its initial calibration point. This can be useful in areas where ISAN is not available, such as on moons.

To use: calibrate a ship by first aligning to the galactic grid if you are inside ISAN range. Then set the IN switch to -1. This will calibrate the INS axes to your current orientation and inherit your current ISAN coordinates if any. You may then use the Wp and autopilot systems as normal to save and return to points you create. 

In order to make waypoints re-usable and transferable between ships, it helps to have a common orientation and positioning system. Conveniently, capital ship and station spawn hangars do just that! If you calibrate your ship the moment it spawns from the hangar and other ships do the same, they all have the same orientation(provided you built your ship facing SSC forwards) and similar position. This means that you can save your current position as a waypoint, and then copy out the string to hand to your friends. Note that each time you go to a location from a different location the capital ship will be facing a different direction and thus will invalidate your previous coordinates for that location. In the future we may find a good way to divine galactic orientation outside of ISAN range. When that happens we can look at maintaining coordinates between jumps to the same location.

The ship accumulates error over time and where it thinks you are may be off by some amount depending on how far you traveled and how much stop and go occured. Generally, the current implementation is enough to allow you to get to zone3 of a moon belt and back to a capital ship with some time to putz about while you are there. It seems to last longer if you come to a stop before turning but it isn't the end of the world if you don't. I am always looking for fellow engineers to help quantify and mitigate sources of error in a mass conscious and low chip fashion. If you would like to contribute to the efforts, please do so.

Mild efforts are progressing toward making a gyro offset version that does not require galactic alignment to match the ISAN grid within the bubble. With this change you could get orientation data more frequently(and with less waiting for stationary status) than the update rate of the triple ISAN mono precision setup and thus support faster autopilot orientations.
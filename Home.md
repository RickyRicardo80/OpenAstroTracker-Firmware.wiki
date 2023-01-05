Welcome to the OpenAstroTracker-Firmware wiki!

Just a placeholder of what will be added to this fork. I've made quite some additions and it's a shame to keep them to myself.

* Support for the Fysetc Mini12864 panel using u8g2. This is a pixel-based device so I've also added support for the LcdMenus to behave properly on a virtual 25x10 lines display ( font size 5x7 ). With all that extra real estate I've added a status display which displays time, temp, battery status, long/lat, ha, ra, dec, heading, alt, azimuth. Bottom 2 rows are the menu as on the other LCD options. Other displays still work. It attaches to EXP1/EXP2 on all Gen L boards. Also, it is all written to be col/row independent. For example, the menu items have hard-coded widths to position them, this is now all automatically set correctly so implementing pixel-based devices with different resolutions shouldn't be that difficult.
* Instead of using the full u8g2/u8x8 fonts, I've manually collected the required characters in a much smaller font definition file.
* Support for encoder input ( because of the mini12864 ). It integrates with the current menus, and replaces the LCDButtons. Initial state is left-right to select menu item. Click enters that menu. Left-right selects parameter, click sets it. If there are more parameters, left-right selects next parameters, etc, which wraps. Long-press acts as back to a previous active menu.
* Moved all menu strings to a separate file, which can be localized but is also used to set short texts for the 16x2 menus, and larger strings on bigger displays.
* Compass support using GY-271 to set an estimate north heading, taking into account localized magnetic north drift. This process is separate from the Auto-PA, the compass is just to set it ballpark north
* WiFi Serial using ESP8266 so Gen L users also can connect via WiFi
* Bluetooth Serial, using HC-06, so Gen L users can also connect using BT, which uses a passthrough of the WiFi serial logic
* Battery status using an analog pin, so my completely stand-alone setup is really stand-alone
* SD-card support on the Mini-12864, which allows a POI menu with for example complete Messies of NGC catalogues, or a personal list, a todo for a specific night, etc.
* Neopixel display backlight for he Mini v2.1, which is (obviously) set to red but is configurable. Mini 1.0/2.0 are also support but dont use neopixel, but 3 pins on Exp1 instead.

All these options are already developed and working on my Gen L v1.0 ( Yes, all this on that old board ). I'll have to pull all these features apart so I can commit them separately, and figure out the correct pins for other boards.

I also have a lot of 3D parts to add, to name a few:
* A phone bracket for a Samsung S22 with has an excellent astrophotography mode in it's Expert RAW app ( Samsung store only ). 
* A holder for a 2" filter which can be positioned before the S22 lens, for example an UHC, O3, Beta etc filter. 
* A modified Auto-PA altitude housing so it can also be set using a turn knob
* An enforced RA wheel, although there already seems to be a similar modified part for this.
* A battery holder which attaches to the Auto-PA 2 platform ( mine is mounted in extruded aluminium )
* Custom small level holder to fit into Auto-PA 2 base
* Added a wellnut in the base holder to connect the top to the base so it doesn't fall apart when picking up the OAT.
* Custom Hall sensor holders


Below instructions are to enable the usage of the Controller Service within Cemu.

Precondition:
- Controller service is installed, running and UDP service is available. See instructions here [[Installation]].
- Cemu is installed. Website: [[https://cemu.info/]]
- Cemuhook is installed. Website: [[https://cemuhook.sshnuke.net/]]

Configuration:

- Open the Cemu application.
- From the Cemu menu bar, select "Options", "GamePad motion source, "DSU1: USB DS4 10:10:10:10:10:10", "By Slot".
- From the Cemu menu bar, select "Options", "Input Settings". 
- On the Input Settings window, select your preferred Controller number tab, usually 1.
- Select "Wii U Gamepad" in the "Emulate Controller" drop down selector.
- Select "DirectInput" in the "Controller Api" drop down selector.
- Select "Wireless Controller" in the "Controller" drop down selector.
- Press the test connection button, right from the "Controller" dropdown, if things went correctly, the plugs are connected.
- If applicable, map the desired buttons to the controller or use a preloaded profile.
- If applicable Create a new profile by entering a name and pressing the "Create" button. Press "Save" to save the profile.

The emulator is now configured, follow below instructions for per game settings.

- In game configuration, certain games make use of motion controls, these are not always configured to be on by default. Check the settings and configure accordingly.
- If the gyro controls feel sluggish or too fast, adjust sensitivity scale in Controller Service - Profiles - Cemu, press "Apply" and verify your changes live in game.

Keep in mind that Cemu uses the absolute position of the device, there is no compensation or calibration for the initial position of your device (yet.. ). As such up/down feels natural but looking left and right requires the device to be held upright.

When testing in game, be sure to press the correct enable button/situation where motion controls are enabled, for example, throwing a Pokéball or aiming with bow and arrow.
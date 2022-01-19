Controller Service features a Helper GUI with several tabs featuring different settings and options. This page provides information on the various possibilities on the different tabs.

## Devices

![Controller Helper Devices Tab](https://user-images.githubusercontent.com/934757/148825472-c520eb81-9dcc-4603-ba6f-833c8be80aeb.png)

The devices tab.

- Xinput Devices, list of (physical) controller inputs that are emulated.

Xinput Details
- Instance ID, ?
- Product ID?
- Device cloak, cloack device check box.
- Device cloak, uncloak on close check box.

Device Details
- Gyrometer detected, ?
- Accelerometer detected, ?
- Touchpad, send touchpad inputs, ?

HID Details

- HID device mode, drop down selection, ?
- Output rate control, ?
- Vibration strength, configure desired vibration strength of device.

## Profiles

![Controller Helper Profiles Tab](https://user-images.githubusercontent.com/934757/148825488-5f4164bd-db3a-4d30-a836-c035f5987df8.png)

Profiles tab, application specific settings, related to the .exe filename.

- Profiles, list of applications for which the ControllerService can be used and options can be set respectively. The application comes preloaded with several popular profiles.
- Profiles, Create new profile. 

Profile Details
- Name, name of executable without extension (case insensitive).
- Path, application name with path prefix for which the profile is applicable.
- Delete profile, remove the profile from your system
- Update profile, apply made changes immediately, applicable for all settings on the profile page and allows for live adjustment in game.

Profile Options
- Passthrough, can access physical controller checkbox, ? (also known as whitelist).
- Use Wrapper, translates XInput call to DirectInput calls checkbox, ?
- Universal Motion Control (UMC), translate gyroscope to control. Tick to enable options on right side pane.

Motion Control Options
- Gyrometer Multiplier, ?
- Accelerometer Multiplier, ?
- Gyro Steering Axis, Roll or Yaw. Select the desired steering axis.
- Invert Horizontal Axis, invert looking left and right motion.
- Invert Vertical Axis, invert looking up and down motion.

Universal Motion Controls (UMC)

UMC allows the user to translate gyroscope inputs straight into joystick inputs (left stick, right stick) making it a universal approach for games that can't be launched through Steam. It is recommended to rely on Steam controller support whenever possible because of how efficient and configurable it is. UMC was made to make sure all games are covered, including Microsoft Store titles.

Style of input, drop down selection:
- Right stick
- Left stick
- Mouse

Enable Button, drop down selection:
- A
- Always on
- B
- Back
- DPad Down
- DPad Left
- DPad Right
- DPad Up
- Left Shoulder
- Left Thumb
- Left Trigger
- Right Shoulder
- Right Thumb
- Right Trigger
- Start
- X
- Y

- Sensitivity, linear increase of the reading. Default: 1000, range 500 - 2000
- Intensity, exponential increase plus compression of higher value. Use this to drastically increase small value at the cost of precision.

## Settings

![Controller Service Settings Tab](https://user-images.githubusercontent.com/934757/148825497-5828c497-2b1a-4cfc-8194-de1201f93589.png)

The Settings tab allows for configuring the Helper interaction behavior and handling the Controller Service.

Interface
- Run at startup, tick to have the Controller Helper application start on Windows boot.
- Start Minimized, tick to have the Controller Helper application start minimized in the system tray.
- Close minimizes, tick to have the Controller Helper application minimize to the system tray when closing the window using the X button.

UDP Server
- Enable, tick to have the UDP server enabled, required for communicating with various applications.
- IP Address field, IP address of the UDP server
- Port field, port of the UDP server
- Apply button, required to be pressed to immediately apply changes made to the UDP server settings.

Controller Service, Service Status
- Install Service
- Start Service
- Delete Service
- Stop Service

Controller Service, Startup type
- Boot, ?
- System, ?
- Automatic, ?
- Manual, the user manually starts the service through windows services manager or through controller helper every time gyro control is wanted.
- Disabled, prevents the service from executing.

## About

About page with version information, credentials, useful links and donation possibility.

![Controller Service About Tab](https://user-images.githubusercontent.com/934757/148825501-7c08521f-f7e0-465e-8944-96abc89bf360.png)
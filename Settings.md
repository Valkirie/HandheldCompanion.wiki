Controller Service features a Helper GUI with several tabs featuring different settings and options. This page provides information on the various possibilities on the different tabs.

## Devices

![Controller Helper Devices Tab](https://user-images.githubusercontent.com/934757/147883104-e9fd0ba9-d9ca-42ab-830e-9665f8395d9b.png)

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
- Vibration strength, ?

## Profiles

![Controller Helper Profiles Tab](https://user-images.githubusercontent.com/934757/147883108-47bda432-8fff-4e0d-96af-09408206f6a1.png)

Profiles tab, application specific settings, related to the .exe filename.

- Profiles, list of applications for which the ControllerService can be used and options can be set respectively. The application comes preloaded with several popular profiles.
- Profiles, Create new profile. 

Profile Details
- Name, desired (human) recognizable name of the profile.
- Path, application name with path prefix for which the profile is applicable.
- Delete profile, remove the profile from your system
- Update profile, apply made changes immediately, applicable for all settings on the profile page and allows for live adjustment in game.

Profile Options
- Passthrough, can access physical controller checkbox, ?
- Use Wrapper, translates XInput call to DirectInput calls checkbox, ?
- Universal Motion Control (UMC), translate gyroscope to control. Tick to enable options on right side pane.

Motion Control Options
- Gyrometer Multiplier, ?
- Accelerometer Multiplier, ?
- Gyro Steering Axis, ?
- Invert Horizontal Axis, ?
- Invert Vertical Axis, ?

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

![Controller Service Settings Tab](https://user-images.githubusercontent.com/934757/147883114-3537367b-59f9-477c-bfc2-ebb15f46e8cd.png)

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

![Controller Service About Tab](https://user-images.githubusercontent.com/934757/147883120-f956ec68-b687-415a-b9f9-73743fa9279c.png)
Warning!!! This is a very preliminary guide, setup is very hacky!

JoyShockMapper is an open source tool for playing games on Windows with your DualSense, DualShock 4, JoyCons, or Pro Controller by converting their inputs into keyboard and mouse inputs. Using Handheld Companion DualShock 4 emulation running on a Windows platform with IMU sensor, these two applications can be used together.

JoyShockMapper:
- [Main Website](http://gyrowiki.jibbsmart.com/)
- [Getting Started Guide](http://gyrowiki.jibbsmart.com/blog:joyshockmapper-guide)
- [Github](https://github.com/Electronicks/JoyShockMapper)

Setup JoyShockMapper with relevant game configuration file.

On the Aya Neo be sure to switch off: Enhance pointer precision in Windows's Mouse Properties -> Options for pointer -> Movement

Make sure no Handheld Companion profile is available for the intended game

Select the DualShock4 controller to be emulated.

Make any adjustments for behavior in the Default profile:
Gyro Steering Axis: Roll

Do not enable UMC!

Gyro Space, JSM has multiple options for gyro algorithms:
Local (LOCAL), the default, feels like looking around with a camera, not ideal for FPS games
World (WORLD_TURN), feels natural for aiming with gyro
Player (PLAYER_TURN), combination of above, feels natural for aiming.

Add the following to the game config file of JSM:
GYRO_SPACE = PLAYER_TURN

When using world or player, the X axis needs to be inverted, when doing this in Controller Service there is no effect, apply in game config:
GYRO_AXIS_X = INVERTED
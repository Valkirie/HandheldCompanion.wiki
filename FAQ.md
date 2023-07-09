# Frequently Asked Questions

Common questions:
- [What is Handheld Companion?](https://github.com/Valkirie/ControllerService/wiki/FAQ#what-is-handheld-companion)
- [How do I use it?](https://github.com/Valkirie/ControllerService/wiki/FAQ#how-do-i-use-it)
- [What is the best way to use my controller in games/emulators?](https://github.com/Valkirie/ControllerService/wiki/FAQ#what-is-the-best-way-to-use-my-controller-in-gamesemulators)
- [What's Universal Motion Control / UMC](https://github.com/Valkirie/ControllerService/wiki/FAQ#whats-universal-motion-control)
- [Should I always use UMC?](https://github.com/Valkirie/ControllerService/wiki/FAQ#should-i-always-use-umc)
- [What if I only want HC for power/TDP settings?](https://github.com/Valkirie/HandheldCompanion/wiki/FAQ#what-if-i-just-want-to-use-handheld-companion-for-power-settings-tdp-and-nothing-else)

Troubleshooting:
- [I can't get my games to receive inputs](https://github.com/Valkirie/ControllerService/wiki/FAQ#i-cant-get-my-application-to-receive-inputs)
- [Certain buttons are greyed out, I can't apply changes through the Helper?](#certain-buttons-are-greyed-out-i-cant-apply-changes-through-the-helper)
- [I uninstalled Handheld Companion from my system but now may Ayaneo's controller no longer works!](#i-uninstalled-handheld-companion-from-my-system-but-now-may-ayaneos-controller-no-longer-works)
- [Double input effects within Steam](#double-input-effects-within-steam)
- [Regular controls work in game but universal motion control does not](#regular-controls-work-in-game-but-universal-motion-control-umc-does-not)
- [I can't see my cursor in game](#mouse-cursor-appears-on-desktop-but-not-in-game)

# Common questions
## What is Handheld Companion?
Check out the repository [README](https://github.com/Valkirie/ControllerService/blob/main/README.md) and the [main project page](https://github.com/Valkirie/ControllerService).

## How do I use it?
Follow the [Installation Guide](https://github.com/Valkirie/ControllerService/wiki/Installation).

## What is the best way to use my controller in games/emulators?
You need to verify which **Input API** is supported in whatever you are using and if you want to use the virtual DS4 specific functions, like motion controls. The following table should help you:

![](https://github.com/Valkirie/ControllerService/blob/bad2e976be2917b0ef0f8224d027fd4dd917128b/FAQ.png)

## What's Universal Motion Control?

UMC allow you to translate gyroscope inputs straight into joystick inputs (left stick, right stick) making it a universal approach for games that can't be launched through Steam. UMC also offers a limited level of flexibility through settings like Enable Button, Sensivity, Intensity.

## Should I always use UMC?

We recommend relying on Steam controller support whenever possible because of how efficient and configurable it is. We made UMC to make sure all games are covered, including Microsoft Store titles.

## What if I just want to use Handheld Companion for power settings (TDP) and nothing else?

First, go to the **Controller** menu on the left side and change the **Connected** option to **Disconnected** under the big picture of the Xbox or PlayStation controller. Next, make sure you **Stop** and **Remove** the Controller service (bottom left corner of the main Controller menu). Finally, make sure your **Controller (Xbox 360 for Windows)** device under Input Devices says **Connected** and **Hide** (which means it is currently not hidden). This will make sure that Handheld Companion is NOT creating a virtual controller for you, and that your physical controller is the only device being used for gamepad inputs.

![](https://i.ibb.co/FJDMbc0/controllerservice.png)

If you want this change to persist whenever you restart, scroll down to the **Controller cloaking** section and turn **Hide controller on connect** to **Off**.

![](https://i.ibb.co/sv8j060/hcpersist.png)

Finally, go to **Profiles** on the left menu. Choose the Default or a custom made profile for the specific application you're running, and scroll down to **Power settings**. Choose your desired TDP setting accordingly.

![](https://i.ibb.co/s6LB5ts/hcprofiles.png)

***


# Troubleshooting
## I can't get my application to receive regular button inputs
Not all modern games natively support DS4 controllers. None of them natively support motion control. To address that issue, you have a few options.

### Application is a game
* To get **generic compatibility**, follow the [Application is not a game guide](https://github.com/Valkirie/ControllerService/wiki/FAQ#application-is-not-a-game).
* To get **extended compatibility** (including motion control), add your game to Steam and follow our [Playing on Steam guide](https://github.com/Valkirie/ControllerService/wiki/Playing-on-Steam).

### Application is not a game
You'll need to create a specific application profile through Controller Helper. Do as follow.
* Start Controller Helper.
* Profiles > Create new profile.
* Select the executable of your targeted application.
* Tick either **Whitelisted** or **Use Wrapper**.

## Certain buttons are greyed out, I can't apply changes through the Helper?
Run the Helper with administrator rights. The Helper works both with and without admin rights, to enact changes within the service, admin rights are required.

## I uninstalled Handheld Companion from my system but now may Ayaneo's controller no longer works!
Reinstall the Handheld Companion run the application as admin. Stop the service. Delete service. Uninstall. See the [[Installation]] page for detailed instructions.

## Double input effects within Steam
If Xbox Extended Feature Support is checked on steam controller settings, uncheck it. (Xbox Extended Feature Support checkmarked and caused steam to load a driver at startup.  I uncheck that, it uninstalled the driver and now I no longer see the xbox360 controller in steam.)
If it's not, click on windows, then type joy.cpl and make sure only one controller is visible.
If only one controller is visible but steam still receive two inputs, restart the device.

Other possible reason is that the "Desktop layout" is enabled. Disable (Available as a toggle in in QuickBar) it and try again.


## My guide button isn't summoning Steam
TODO

## Regular controls work in game but Universal Motion Control (UMC) does not
Double check the correct executable (*.exe file) is used in your profile settings. Some games have multiple or a main which opens a specific sub version, for example a 32 or 64 bit variant, which is the one that needs to be selected. Example:

Does not work: "C:\Games\Windows\Ghostrunner\Ghostrunner.exe"

Does work: "C:\Games\Windows\Ghostrunner\Ghostrunner\Binaries\Win64\Ghostrunner-Win64-Shipping.exe"

It's possible to check which executable is actually running throught Taskmanager -> Processes tab -> Background Processes list, looks for your game name.

In case of doubt, try all.

## Mouse cursor appears on desktop but not in game

Some games expect a hid mouse to be connected in order to show a cursor. Install HP virtual mouse driver found here: [Download](https://drive.google.com/file/u/0/d/1vspI0E4H1pKJtfIPtcAw-EYV5oINolqE/view?pli=1)

[Information](https://h30434.www3.hp.com/t5/Software-Archive-Read-Only/No-mouse-pointer-RGS-7-3-2-on-Windows10-64bit/td-p/6063958)
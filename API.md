The Controller Service application supports a CLI API. See below for an overview of options.

ControllerHelper.exe profile

* --whitelist (Optional if present, application can access physical controller)
* --wrapper (Optional if present, application will rely on wrapper dll to translate directinput calls to xinput calls)
* --umc (Optional if present, will translate gyroscope to controls)
* --input (Optional value has to be within InputStyle)
* --trigger (Optional value has to be within GamepadButtonFlags)
* --exe (Required path to executable)

Example: 

ControllerHelper.exe profile --wrapper --umc --input=1 --trigger=65536 --exe="C:\Users\benja\AppData\Local\Playnite\Playnite.DesktopApp.exe"

ControllerHelper.exe device

* --cloak (Optional if present, cloak the physical controller)
* --mode (Required value has to be within HIDmode)

Example:

ControllerHelper.exe device --cloak --mode=1

ControllerHelper.exe service

* --action (Required value has to be within ProfileServiceAction)

Example:

ControllerHelper.exe service --action="install"
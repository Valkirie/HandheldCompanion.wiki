## OEM buttons remapping

Handheld Companion allows for remapping the two front buttons (OEM 1 and OEM 2) and both back buttons (currently as one, OEM 3). Disable Armoury Crate and reboot the device to be able to do so.

### Disabling Armoury Crate
- Through Windows start, type "Services"
- In the service list, find and disable startup for: ARMOURY CRATE SE Service and Armoury Crate Control Interface

## Updating Bosch IMU drivers (aka Gyro)
Per default, the devices currently ship with Bosch Accelerometer drivers version 1.0.1.4 which do not have a functional gyroscope. 
* Update to 1.0.1.5 using the following [file and script](https://github.com/Valkirie/HandheldCompanion/releases/download/0.16.2.2/UMDF2.0_BMI323_v1.0.1.5_Signed_Win11_22H2_V2.zip). 
* Install by running the **Install drivers.bat** file.

## Using Armoury Crate and Handheld Companion at the same time
It's possible to use both these apps at the same time, keep the following in mind:
* AC takes priority on the special OEM buttons
* AC gamepad mode set to Automatic can cause trouble for HCs controller
* HCs manual and AutoTDP works

## Handheld Companion does not support LED and fan control on the ROG Ally as of yet.

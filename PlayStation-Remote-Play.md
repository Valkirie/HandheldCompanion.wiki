For Playstation remote play, you have two choices. Chiaki- an open-source implementation of the PlayStation remote play client or the official remote play client. Both approaches have pitfalls. So, please read the guide to choose what works best for you.  

## Setting up Handheld Companion (HC)

1. Open the main Handheld Companion (HC) window.
2. Navigate to the controller page.
3. In the "Controller" section, select the "Emulated DualShock 4 Controller" option from the dropdown menu.
![image](https://github.com/Valkirie/HandheldCompanion/assets/28574129/55d3116d-fd26-42e9-91e4-20b26012c383)

## Enabling DS4 touchpads on non steamDeck hardware 

1. Go to the hotkeys menu
2. Find the "Display Virtual trackpads" setting and set your preferred shortcut
![image](https://github.com/Valkirie/HandheldCompanion/assets/28574129/38aec399-6d89-4e7a-a427-ba3194763ff0)
3. To modify the look and position of the virtual trackpads, go to the overlay tab and go to the trackpad options
![image](https://github.com/Valkirie/HandheldCompanion/assets/28574129/1f313c11-ed93-47bd-bfa8-1e811c896275)


## Setting up Chiaki

For Windows handhelds, you can either use the official [Chiaki release](https://sr.ht/~thestr4ng3r/chiaki/) or the [QT6 Fork](https://github.com/jbg77/chiaki/releases/tag/v0.1.0-alpha). The official release does not support the touchpad on the DS4 controller, while the fork does. Again the choice is up to you. 

The official guide for setting up Chiaki is still valid for the recommended fork. Follow the steps below to set up Chiaki for remote play: https://sr.ht/~thestr4ng3r/chiaki/#obtaining-your-psn-accountid


Once you have successfully set up Chiaki, you can enjoy remote play on your PS4 or PS5 console.
![image](https://github.com/Valkirie/HandheldCompanion/assets/28574129/ba40b035-4592-444a-b6c4-943efe8e0137)

## Setting up The Offical PlayStation app 

1. Download the [remote play 5.5.0 installer](https://drive.google.com/u/0/uc?id=1_h9oyBAUykWM0KgUMLg-F9EVYQqoUviR&export=download). **Later versions will not work with HandHeld companion**  
2. Download the [remote play patcher](https://cdn.discordapp.com/attachments/1070249534321610793/1121324356832862268/Release.zip). This will patch the installer above to allow remote play across the internet. 
3. Run the PlayStation installer, and complete the setup process. Make sure to keep the installation location default 
<img width="485" alt="image" src="https://github.com/Valkirie/HandheldCompanion/assets/28574129/20f00aae-6ad5-4f8e-9070-f0189e46c35a">

4. on the first time launch, you will get a prompt to update, **select No**, and you should get a get a following prompt saying the home network will be used for remote play  

<img width="654" alt="image" src="https://github.com/Valkirie/HandheldCompanion/assets/28574129/21a37b7a-128f-4387-9265-ae92682905ae">  
  
5. complete the setup process  

6. After completing the setup process, close the remote play app and unzip the second folder  

7. Run `remoteplay-version-patcher.exe`   
<img width="681" alt="image" src="https://github.com/Valkirie/HandheldCompanion/assets/28574129/6d0b744f-d65e-4f21-81b1-6a3652d10aa8">

After running the patcher, you should be able to remote play into your Sony device without any issues.



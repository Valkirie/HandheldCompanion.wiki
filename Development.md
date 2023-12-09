Development of HC is primarily done using Visual Studio 2022 Community Edition. It is highly recommended to develop on a handheld (preferably docked), but not strictly required.

Visual Studio 2022 can be downloaded from the Microsoft website here: [Visual Studio 2022 Community](https://visualstudio.microsoft.com/vs/community/)

During installation, choose the .NET Desktop Development option: 

![afbeelding](https://github.com/Valkirie/HandheldCompanion/assets/14330834/624bf87b-b42b-4eca-8bc1-4694caf5b251)

Once the application has been built, Inno Setup is used to create an installer. [Inno Setup Download](https://jrsoftware.org/isdl.php)

In case HC has not been already installed on this device, it's possible HidHide and or Vigem are missing. These can either be installed from the redist folder of the repo or from their respective GitHub release pages.

[HidHide](https://github.com/nefarius/HidHide/releases)

[Vigem](https://github.com/nefarius/ViGEmBus/releases)
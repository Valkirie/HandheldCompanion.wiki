### Update version number

* Update ControllerService.iss line ~382 and ControllerService-offline line ~244 version number and configuration type (release or debug)
* Update ControllerService/AssemblyInfo1.cs
* Update HandheldCompanion/HandheldCompanion.csproj
* Commit/Push etc

### Build

* Set VS to Release
* Clean the solution
* Delete the bin folder
* Compile (build solution)
* Rebuild Controller Service
* Run the default and offline installer iss files

### Release

* Go to Github page release
* Create a new release in github releases page "Draft new release"
* Build format name same as before.

### Formats

Github release

```
A new HC release, with a focus on bug fixes and controller connection improvements.

## What's Changed

**Improvements**
- **Improved something**, with better something.

**Bugfixes**
- Fixed an issue that would 
```

Discord
```
Hey @everyone a new public HC release, version 0.20.3.0.  Some awesome new features, new device support and tons of bug fixes! 🥳 

Update from within the app on the settings page or download it here: https://github.com/Valkirie/HandheldCompanion/releases/tag/0.20.3.0
 
### What's Changed

Notes, if any

**Improvements**
- **Implemented new feature**, description
- **Improved something**, description

**Bugfixes**
- Fixed an issue with 
```

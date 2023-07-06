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
@everyone Handheld Companion version 0.16.2.3 is now available. 🥳 

https://github.com/Valkirie/HandheldCompanion/releases/tag/0.16.2.3

## What's Changed

**Improvements**
- **Controller power cycle**, forces a restart of 

**Bugfixes**
- Fixed an issue 
```

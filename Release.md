### Update version number

* Update ControllerService.iss line ~408 and ControllerService-offline line ~244 version number and configuration type (release or debug)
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

`## What's Changed`

`**Features**`
`- Text`

`**Improvements**`
`- Text`

`**Bugfixes**`
`- Text`

`**Tickets closed**`

`#1234`

Discord

`New release version 0.11.5.0. :partying_face: `
`https://github.com/Valkirie/ControllerService/releases/tag/bin-rc-0.10.1.0`

`> **Features**`
`> `
`> - Text`
`> `
`> **Improvements**`
`> `
`> - Text`
`> `
`> **Bugfixes**`
`> `
`> - Text`

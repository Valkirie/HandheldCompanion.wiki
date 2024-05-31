Development of HC is primarily done using Visual Studio 2022 Community Edition. It is highly recommended to develop on a handheld (preferably docked), but not strictly required.

Visual Studio 2022 can be downloaded from the Microsoft website here: [Visual Studio 2022 Community](https://visualstudio.microsoft.com/vs/community/)

During installation, choose the .NET Desktop Development option: 

![afbeelding](https://github.com/Valkirie/HandheldCompanion/assets/14330834/624bf87b-b42b-4eca-8bc1-4694caf5b251)

Once the application has been built, Inno Setup is used to create an installer. [Inno Setup Download](https://jrsoftware.org/isdl.php)

In case HC has not been already installed on this device, it's possible HidHide and or Vigem are missing. These can either be installed from the redist folder of the repo or from their respective GitHub release pages.

[HidHide](https://github.com/nefarius/HidHide/releases)

[Vigem](https://github.com/nefarius/ViGEmBus/releases)

## Merging from Early Access to Public

This is not great, but it is what it is. Basically, merge all commits from EA to Public, then do another commit with all the files overwritten.

Possibility 1. 
Steps to start merging through local main on your desktop.

1. On GitHub, for public repo, create branch from Main
1. In GitHub Desktop client, open the EA repo, main branch, change the primary remote repository to the public one
1. Fetch the (new) remote, it should indicate the new commits in EA as push and the new changes in Public as pull, so say 300/20 currently
1. Hit pull to start the whole merge conflict interaction...

1. Once this is done, you can create branch from local Main and push that new branch to Github and merge with remote main
1. Delete local main and pull it again from remote main

Possibility 2.

Before starting, make sure: 
- There are no left over branches on your public repo with names like MoveEAToPublic and that Github Desktop client initial remote repo is set to the right one.

1. On your local EA main branch, make a branch, call it "EAMergeToPublic" or something
1. In GitHub Desktop client, open the EA repo, main branch, change the primary remote repository to the public one
1. Push the new "EAMergeToPublic" branch to my own fork on Github (as I do normally)
1. Go to github and create a PR with the newly pushed branch (which is xxx ahead based on EA and xx behind based on public)
1. In GitHub Desktop client, change back the primary remote repository to the EA one.
1. In GitHub Desktop client, open the Public repo and check the pull requests
1. In the local public repo, be sure to have "main" brance selected, create a new branch and at the bottom of the UI, choose a branch to merge into it, choose the PR, rebase and start with rebase conflicts... (accept everything from the new EAMergeToPublic branch)
1. Push to public remote and merge/rebase there
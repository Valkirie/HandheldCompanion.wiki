This guide explains how to create a profile for Xbox Live Gamepass games.

* Navigate to the Profile page from the menu on the left side
* At the top, click the "+ Create a new profile" button.
* Navigate to the desired game installation folder, set the file type selection filter to .xml (bottom right of window dialogue). Select Appmanifest.xml. A new profile will be created.

Microsoft enforce super strong securities to its gamepass folders. Therefore it's not even possible to get read access to executable files there.

Known issues:
* Appmanifest points to a launcher rather than the game executable. This can be seen in the profile path. Possible solutions:
** Edit the default profile.
** Manually create a profile and drop it in the following folder user/MyDocuments/handheldcompanion/profiles. This way it's possible to point to any desired file.


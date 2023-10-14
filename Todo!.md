**TODO's:**

## Version locking and fallback

I'd like to add a module, likely called from the command line, that opens a dialog listing the last 5 versions of either Beta or Stable depending on user's choices. You would then have the option to choose a previous version and lock the app to that version until you "unlock" it. 

The use-case for this would be if a bad update was released, and the user needed/wanted to fall back to an older version until the issues were resolved. Or if they lost certain functionality and would rather have a specific version instead of the newest versions.

## Reading the current version from the local file system

I've found where Emby keeps its version locally on Debian. I plan on using it as a fallback for when the system is down or not available to feed me the latest installed version. 

***
**DONE:**


## Self-update...update

This has been done. The app keeps itself up to date, and the first thing it does is check to see if there is a more recent version. If there is, it downloads it, installs it, and restarts itself from the top. So any changes I roll out become active on that very run. 
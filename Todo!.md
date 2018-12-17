# Self-update...update

I would like to split all the different functions out into separate scripts that are all called by the main master script. This should allow me to be able to better control what modules run when and why. For example currently the app has to have a full run to update to a new app version. It then has to be ran again, or user has to wait for next scheduled run, before the changes are implemented.

What I'd like to do instead is always check for a script update first, update the script if there is an update, then run the script again. 

# Version locking and fallback

I'd like to add a module, likely called from the command line, that opens a dialog listing the last 5 versions of either Beta or Stable depending on users choices. You would then have the option to choose a previous version and lock the app to that version until you "unlock" it. 

The use-case for this would be if a bad update was released, and the user needed/wanted to fall back to an older version until the issues were resolved. Or if they lost certain functionality and would rather have a specific version instead of the newest versions.     
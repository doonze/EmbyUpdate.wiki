It is highly suggested to ensure you have Python 3 installed. Every Linux distro is different but on Debian or it's derivatives you would install it like so:

`# apt install python3 `

EmbyUpdate runs just as well on Python 2, however it always tries Python 3 commands first. Just in general usage it's a better idea to run it as Python 3 if you can. You can do so like this:

`# python3 embyupdate.py`

## Install

There are multiple ways to install the script. The official and suggested way is to download the .zip file and install from that. I suggest first creating a directory in your home directory for the script to live in. You can do so like this:

`mkdir embyupdate`

If your doing this from command line, next you want to change to that new directory you just created.

`cd embyupdate`

Now you want to download the latest zip from github. Go the the releases page, find the release you want, then right click on the link to the source zip. From the right click menu click on the Copy Link option (will depend on your browser). Then from the command line run:

`wget https://github.com/doonze/EmbyUpdate/archive/2.0.zip`

Of course using the link you copied and not the one above.

Unzipping is simple now that you have the file downloaded:

`unzip -j 2.0.zip`

That will unzip all the files into the current directory. And that's it. The script is now installed. 

All you have to do to run the script the first time is issue the config command:

`python3 embyupdate.py -c`

The script will guide you through the config process. Once finished it will create the config file and run an update/install. You only have to do this once. In the future you will only need to run the config command again if you went to change a configuration option.

Once unzipped remove the zip file to keep things nice and tidy:

`rm 2.0.zip`

## Setup

Once you have the files unzipped in your desired directory, simply run the below command to create the initial config file. 
```
python3 embyupdate.py --config
```
If you try to run the script before running the config command it will tell you to run the config command first and exit. You only have to run config command the very first time, once it's created you never have to run it again. However if you ever want to make any changes to the configuration you can run it on demand at any time. It will save any changes and run a update attempt with the new settings.

See the configuration page for more info on the config options. 
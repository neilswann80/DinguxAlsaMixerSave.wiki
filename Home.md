Installation:

It's easier if you have a Linux PC... or make yourself a Ubuntu Live USB and boot your computer from that. You can also do it via ssh from Windows and Linux, but that's trickier to explain)

Grab my versions of `S91alsaSettings` and `alsactl` from:
https://github.com/neilswann80/DinguxAlsaMixerSave/releases/tag/alamixer

First, you need to put the script on the primary (OpenDingux) card:
Place the card in a usb reader connected to linux.
Two partitions should get mounted, we want the larger 2GB ish one.
Copy `S91alsaSettings` to `/media/data/local/etc`
Right-click on the etc folder and choose open in terminal
then type:
`sudo mv ./S91alsaSettings ./init.d`
(if it prompts for a password on a linux live usb it should be blank)

Then on the secondary (games) card:
create a folder called `ALSA` and place `alsactl` in it.

That should be it! But like I said, if you want AlsaMixer settings to be saved properly, after making changes in AM, press `select` to exit, then immediately press `start` and restart/shutdown the device. If you use the D-pad at any point between setting volumes in AM and the restart/shutdown it changes the AM volume level.
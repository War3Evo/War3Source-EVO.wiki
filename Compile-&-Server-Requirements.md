# Compile Requirements:

## To compile:

SourceMod 1.9 or less is required for compiling.
To compile for yourself, SourceMod 1.9 or less Compiler is a must!

SourceMod 1.9:

* Linux: http://www.sourcemod.net/latest.php?version=1.9&os=linux
* Windows: http://www.sourcemod.net/latest.php?version=1.9&os=windows

# Server Requirements:
## Steam Game Server Account Management
Just in case you forgot...

You'll need to set this up for your server:
[https://steamcommunity.com/dev/managegameservers](https://steamcommunity.com/dev/managegameservers)

## Download and put on your server:

MetaMod and SourceMod Latest:

* SourceMod Stable Latest: https://www.sourcemod.net/downloads.php?branch=stable
* MetaMod Stable Latest: https://www.metamodsource.net/downloads.php?branch=stable

## Sounds:
If you find your missing a sound, please post in issues.

[https://github.com/War3Evo/War3Source-EVO/tree/master/sound/war3source](https://github.com/War3Evo/War3Source-EVO/tree/master/sound/war3source)

## Make sure you:
* use my version of war3source.ini and war3sourceMVM.ini in the configs section.
* use war3source_tf2.cfg for TF2 and war3source_csgo.cfg for CSGO in the cfg section.
* use only my version of the translation files.
* install from my version of the gamedata
* use and modify my version of the war3source configuration (cfg) files
* download and install steamtools extension: https://forums.alliedmods.net/showthread.php?t=236206

## Notes
Compiles fine for TF2, but you may need certain extensions to run.

You need to go to change the contents in the file War3Source-EVO/addons/sourcemod/scripting/include/GAME_SWITCHER/currentgame.inc in order to compile for your platform

see [https://github.com/War3Evo/War3Source-EVO/wiki/TF2-File-Directory-(addons-folder)](https://github.com/War3Evo/War3Source-EVO/wiki/TF2-File-Directory-(addons-folder)) for an idea of possible files you might be missing.  Not all the files in there are required, but gives you a basic idea where things go.


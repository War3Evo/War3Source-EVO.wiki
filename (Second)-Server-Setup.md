# Server Requirements:

## Download and put on your server:

**Steps in Order:**

[MetaMod Installation](https://wiki.alliedmods.net/Installing_Metamod:Source)

[SourceMod Installation](https://wiki.alliedmods.net/Installing_SourceMod)

1. MetaMod Stable Latest: https://www.metamodsource.net/downloads.php?branch=stable
1. SourceMod Stable Latest: https://www.sourcemod.net/downloads.php?branch=stable
1. Download Plugin for your server: https://forums.alliedmods.net/showpost.php?p=2430764&postcount=1

### LINUX EXAMPLE:

EXAMPLE DIRECTORY /home/steamgameserver/hlserver/fof/fof

make sure your in a directory that contains these 3 directories:

* bin
* cfg
* maps

**Steps in Order:**

1. wget https://mms.alliedmods.net/mmsdrop/1.11/mmsource-1.11.0-git1148-linux.tar.gz
1. tar xvf mmsource-1.11.0-git1148-linux.tar.gz
1. wget https://sm.alliedmods.net/smdrop/1.11/sourcemod-1.11.0-git6928-linux.tar.gz
1. tar xvf sourcemod-1.11.0-git6928-linux.tar.gz
1. wget "https://forums.alliedmods.net/attachment.php?attachmentid=199419&d=1675454483" -O war3source-evo.zip
1. unzip -o war3source-evo.zip

**For War3Source-EVO:**

**Do NOT extract inside the addons folder.**

In the directory that you extract the plugins should have these sub directories (and other directories depending on game):

* addons
* bin
* cfg
* maps

## Make sure you:
* use my version of war3source.ini and war3sourceMVM.ini in the configs section.
* use war3source_tf2.cfg for TF2 and war3source_csgo.cfg for CSGO in the cfg section.
* use only my version of the translation files.
* install from my version of the gamedata
* use and modify my version of the war3source configuration (cfg) files
* download and install steamtools extension: https://forums.alliedmods.net/showthread.php?t=236206

NOTE: steamtools extension is included in the War3Source-EVO Github and should be included in any future download of the plugins.

## Notes
see [https://github.com/War3Evo/War3Source-EVO/wiki/TF2-File-Directory-(addons-folder)](https://github.com/War3Evo/War3Source-EVO/wiki/TF2-File-Directory-(addons-folder)) for an idea of possible files you might be missing.  Not all the files in there are required, but gives you a basic idea where things go.

## Linux shell script(s) example(s)

### Requires Linux screen application

Basic commands:

To resume a screen:
* screen -r 

To exit a screen while keeping it in background:
* CTRL + A, then D

To scroll back:
* CTRL + A, then ESC
* Then use Page up or Page down or Arrow Up or Arrow Down

To kill a screen (while using screen)
* CTRL + C

To install screen
* sudo apt-get install screen

Changes you need to make:

* sv_setsteamaccount
* ip
* port
* map
* maxplayers
* steamcmd_script

startFOF.sh

* #!/bin/sh
* screen -dmS fof /home/steamgameserver/hlserver/fof/srcds_run +ip 1.2.3.4 +port 27015 -autoupdate +sv_pure 0 +map fof_nest.bsp +maxplayers 24 +exec server.cfg +sv_setsteamaccount B834BA92JD9AK9RF392JRF9FVJ392KRF -steam_dir /home/steamgameserver/hlserver -steamcmd_script /home/steamgameserver/hlserver/steamcmd/updateFOF

/home/steamgameserver/hlserver/steamcmd/updateFOF is a text file that contains server update information

example script:

## FOF
* force_install_dir /home/steamgameserver/hlserver/fof
* login anonymous
* app_update 295230
* validate
* quit

# Wiki Link - (Third)-Server-Configuration

[Wiki Link - (Third)-Server-Configuration](https://github.com/War3Evo/War3Source-EVO/wiki/(Third)-Server-Configuration)
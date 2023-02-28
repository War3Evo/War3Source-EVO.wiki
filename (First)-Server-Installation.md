# Easiest Method (install script)

It will install everything. Steam Server, SourceMod, MetaMod, and War3Source-EVO!

1. Debian 11 server
2. Get copy of install script from https://github.com/War3Evo/War3Source-EVO

You only need the script.  It will auto download the whole git to compile it.  This is not a update script!

* CSS: installcss.sh
* CSGO: installcsgo.sh
* TF2: installtf2.sh
* FOF: installfof.sh

change file in debian to be executable:

`chmod a+x installcsgo.sh`

Run script as a SUDO user, but don't use sudo command.  It will prompt as needed:

**Do this:** `./installcsgo.sh`

**Don't do this: sudo ./installcsgo.sh**

It will prompt you for information as it is needed.

# What you need to do

Follow this order and use the wiki like a reference guide:

1. Create Your steam server game account first!
1. Install SteamCMD
1. Use SteamCMD to install your game server mode, either css,csgo,tf2, or fof
1. Install MetaMod
1. Install SourceMod
1. Install War3Source-EVO
1. Configure your server
1. Configure cfg/war3source_*.cfg

The * is your game mode.  Either css, csgo, tf2, fof in all lowercase letters.

* Start your server

# Links

NOTE: I couldn't fine dedicated information on CSS or FOF... those you'll probably have to dig around.  Check out Other Game Modes links below.

Information below based on OpenVZ Debian (Lateset) server

Recommended for your OpenVZ server: Please use my affiliate link as it will help me out.  Thank you! [https://clientarea.ramnode.com/aff.php?aff=1227](https://clientarea.ramnode.com/aff.php?aff=1227)

## Dedicated Server Memory Requirements

Having more memory reduces server lag.  You can start out with minimum, and upgrade your ram as needed.

minimum / better / recommended

* CSS - 512 MB / 768 MB / 1 GB
* CSGO - 1 GB / 1 GB + 256MB RAM / 2 GB
* FOF - 512 MB / 768 / 1 GB
* TF2 - 512 MB / 768 MB / 1 GB

if you plan on running Apache web server with php, mysql add 2 GB of RAM on the same server for fastDL.

if you plan on running nginx web server with php, sqlite add 128 of RAM on the same server for fastDL.

## Dedicated Server Hard Drive Requirements

Make sure your server has enough room (Totals from my server)

* CSS - probably the same as TF2
* CSGO - 35G (metamod, sourcemod, war3source-evo)
* FOF - 3.4G (metamod, sourcemod, war3source-evo)
* TF2 - 9.3G (metamod, sourcemod, war3source-evo)

# Required by Steam

## Ports

[Source_Dedicated_Server](https://developer.valvesoftware.com/wiki/Source_Dedicated_Server)

The ports SRCDS officially requires are: 

* 27015 TCP/UDP (game transmission, pings and [RCON](https://developer.valvesoftware.com/wiki/RCON)) - Can be changed using -port on startup
* 27020 UDP ([SourceTV](https://developer.valvesoftware.com/wiki/SourceTV) transmission) - Can be changed using +tv_port on startup
* 27005 UDP (Client Port) - Can be changed using -clientport on startup
* 26900 UDP (Steam Port, outgoing) - Can be changed using -sport on startup
* SRCDS has also been spotted opening connections on 27005 and 51840 UDP, but these may be outbound only. 

## Create a Steam Game Server Account

Using the steam app id below, use this link below to create a steam server game account

[Steam Game Server Account Management](https://steamcommunity.com/dev/managegameservers)

**How to find steam app id:**

You need to visit the steam store in a browser, then look for the number in the browser:

example: store.steampowered.com/app/**730**/CounterStrike_Global_Offensive/

**730** is the steam app id for CSGO

### Steam App IDs for supported games:

* CSS - https://store.steampowered.com/app/240/CounterStrike_Source/ - 240
* CSGO - https://store.steampowered.com/app/730/CounterStrike_Global_Offensive/ - 730
* FOF - https://store.steampowered.com/app/265630/Fistful_of_Frags/ - 265630
* TF2 - https://store.steampowered.com/app/440/Team_Fortress_2/ - 440

### Steam App IDs for (future) supported games:

* L4D - https://store.steampowered.com/app/500/Left_4_Dead/ - 500
* L4D2 - https://store.steampowered.com/app/550/Left_4_Dead_2/ - 550

## Download and install SteamCMD (required by all servers)

### NOTE: THESE ARE DIFFERENT FOR SteamCMD than for registering your steam game server account!

https://developer.valvesoftware.com/wiki/Dedicated_Servers_List

### Dedicated server App IDs for supported games:

* CSS - 232330
* CSGO - 740
* FOF - 295230
* TF2 - 232250

### Dedicated server App IDs for (future) supported games:

* L4D - 222840
* L4D2 - 222860

[SteamCMD download page](https://developer.valvesoftware.com/wiki/SteamCMD#Downloading_SteamCMD)

# SteamCMD must be installed first

You must be able to execute SteamCMD and see the terminal before anything below is useful.

# Steps are in order
**validate** is only used in a script and not command line

Below is part of a script to update the server, but you can also use them to install a server

## These are examples, please change the directories for your server:

## TF2
1. force_install_dir /home/steamgameserver/hlserver/tf2
1. login anonymous
1. app_update 232250
1. validate
1. quit

## CSGO
1. force_install_dir /home/steamgameserver/hlserver/csgo
1. login anonymous
1. app_update 740
1. validate
1. quit

## FOF
1. force_install_dir /home/steamgameserver/hlserver/fof
1. login anonymous
1. app_update 295230
1. validate
1. quit

# Optional (FastDL server setup)

**HIGHLY RECOMMENDED FOR CSGO:**
if you don't do this for csgo, you'll have to have your players always type in this command in their console (must enable developer mode) sv_allowupload 1 every time before they login to your server!  I don't currently know how to force csgo to save that into the client so they don't have to do it every time.  It's default 0 on start up of game.

**Optional for all other server games**

[https://developer.valvesoftware.com/wiki/FastDL](https://developer.valvesoftware.com/wiki/FastDL)

# Wiki Link - (Second)-Server-Setup

[Wiki Link - (Second)-Server-Setup](https://github.com/War3Evo/War3Source-EVO/wiki/(Second)-Server-Setup)

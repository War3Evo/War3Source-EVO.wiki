# Links

NOTE: I couldn't fine dedicated information on CSS or FOF... those you'll probably have to dig around.  Check out Other Game Modes links below.

# Required by Steam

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

Quick reference to command line commands:

[https://github.com/War3Evo/War3Source-EVO/wiki/SteamCMD-commands](https://github.com/War3Evo/War3Source-EVO/wiki/SteamCMD-commands)

# Optional (FastDL server setup)

**HIGHLY RECOMMENDED FOR CSGO:**
if you don't do this for csgo, you'll have to have your players always type in this command in their console (must enable developer mode) sv_allowupload 1 every time before they login to your server!  I don't currently know how to force csgo to save that into the client so they don't have to do it everytime.  It's default 0 on start up of game.

**Optional for all other server games**

[https://developer.valvesoftware.com/wiki/FastDL](https://developer.valvesoftware.com/wiki/FastDL)

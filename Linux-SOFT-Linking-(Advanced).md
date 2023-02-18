# Soft Linking SourceMod and MetaMod

If you have more than one game server in the same hard drive, it's better to soft link sourcemod and metamod because it will save you hard drive space and updating is very easy, because you don't have to update every single server.  You just update sourcemod and metamod directories only once and then restart all your servers.

### _Do not soft link War3Source-EVO_ plugins directory, but you can link everything else like cfgs, config, sound, etc. because it is created specifically for each game server mode.. If you want to soft link for multiple servers of the same type, that is fine.

Creating a link to one directory is a common use case of the ln command. The syntax is the same as creating a soft link to a file:

ln -s TARGET_DIR LINK_NAME

First I download Sourcemod and Metamod in my server directory:

[https://www.metamodsource.net/downloads.php?branch=stable](https://www.metamodsource.net/downloads.php?branch=stable)

[https://www.sourcemod.net/downloads.php?branch=stable](https://www.sourcemod.net/downloads.php?branch=stable)

```
wget https://sm.alliedmods.net/smdrop/1.11/sourcemod-1.11.0-git6931-linux.tar.gz && wget https://mms.alliedmods.net/mmsdrop/1.11/mmsource-1.11.0-git1148-linux.tar.gz
```

Then I extract them both:

```
tar -xvf sourcemod-1.11.0-git6931-linux.tar.gz && tar -xvf mmsource-1.11.0-git1148-linux.tar.gz
```
then I download War3Source-EVO: (the web address will change as I update it)

```
wget "https://forums.alliedmods.net/attachment.php?attachmentid=199562&d=1676151502" -O war3source-evo.zip
unzip -o war3source-evo.zip
```

**This is "advanced" because I won't explain everything... I'm just going to copy paste commands I used to do this... I might forget some, but this is to give you a basic idea that you can run with.**

CSS:

in directory ~/hlserver/css/cstrike

`cd ~/hlserver/css/cstrike`

then I soft link them:

`ln -s  ~/hlserver/sound .`

in directory: ~/hlserver/css/cstrike/addons

`cd addons`

`ln -s /home/steamgameserver/hlserver/addons/metamod .`

nano metamod.vdf

Paste into file:

```
"Plugin"
{
        "file"  "../cstrike/addons/metamod/bin/server"
}
```

`mkdir sourcemod`

`cd sourcemod`

`ln -s /home/steamgameserver/hlserver/addons/sourcemod/bin .`

`ln -s /home/steamgameserver/hlserver/addons/sourcemod/extensions .`

`ln -s /home/steamgameserver/hlserver/addons/sourcemod/data .`

`ln -s /home/steamgameserver/hlserver/addons/sourcemod/gamedata .`

`ln -s /home/steamgameserver/hlserver/addons/sourcemod/translations .`

`mkdir configs`

`mkdir plugins`

`mkdir scripting`

`mkdir logs`

You'll need to fill configs and plugins with files.

Here is my list:

~/hlserver/css/cstrike/addons/sourcemod/configs

```
admin_groups.cfg      adminmenu_grouping.txt  admins_simple.ini              databases.cfg  plugin_settings.cfg           war3sourceMVM.ini
admin_levels.cfg      adminmenu_sorting.txt   banreasons.txt                 geoip          spawn-config-cp_dustbowl.cfg  war3sourcesounds.cfg
adminmenu_cfgs.txt    admin_overrides.cfg     core.cfg                       languages.cfg  sql-init-scripts
adminmenu_custom.txt  admins.cfg              corners-wards-cp_dustbowl.cfg  maplists.cfg   war3source.ini
```

~/hlserver/css/cstrike/addons/sourcemod/plugins

```
admin-flatfile.smx                War3Source_002_HumanAlliance.smx      War3Source_017_Hammerstorm.smx           War3Source_Addon_CSGO_XPGOLD_events.smx
adminhelp.smx                     War3Source_004_NightElf.smx           War3Source_019_DarkElf.smx               War3Source_Addon_Full_Player_Information.smx
adminmenu.smx                     War3Source_009_CorruptedDisciple.smx  War3Source_020_Dragonborn.smx            War3Source_Addon_Hud_Info.smx
antiflood.smx                     War3Source_010_SoulReaper.smx         War3Source_021_Fluttershy.smx            War3Source_Addon_LevelUpParticle.smx
basebans.smx                      War3Source_011_BloodHunter.smx        War3Source_022_Rarity.smx                War3Source_Addon_ShopItems2.smx
basechat.smx                      War3Source_012_Naix.smx               War3Source_057_LightBender.smx           War3Source_Addon_ShopItems.smx
basecommands.smx                  War3Source_013_SuccubusHunter.smx     War3Source_Addon_AdminConsole.smx        War3Source_Addon_Sound_Change.smx
basecomm.smx                      War3Source_014_Chronos.smx            War3Source_Addon_AdminMenu.smx           War3Source_Addon_VIP_XPGold.smx
                                  War3Source_015_Lich.smx               War3Source_Addon_Auction_House.smx       War3Source.smx
War3Source_001_UndeadScourge.smx  War3Source_016_SacredWarrior.smx      War3Source_Addon_Client_Preferences.smx
```

If I left something out, just create a discussion about it.

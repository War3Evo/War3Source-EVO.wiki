# Soft Linking SourceMod and MetaMod

If you have more than one game server in the same hard drive, it's better to soft link sourcemod and metamod because it will save you hard drive space and updating is very easy, because you don't have to update every single server.  You just update sourcemod and metamod directories only once and then restart all your servers.

### _Do not soft link War3Source-EVO_ plugins directory, but you can link everything else like cfgs, config, sound, etc. because it is created specifically for each game server mode.. If you want to soft link for multiple servers of the same type, that is fine.

Creating a link to one directory is a common use case of the ln command. The syntax is the same as creating a soft link to a file:

ln -s TARGET_DIR LINK_NAME

First I download Sourcemod and Metamod in my server directory:

[https://www.metamodsource.net/downloads.php?branch=stable](https://www.metamodsource.net/downloads.php?branch=stable)

[https://www.sourcemod.net/downloads.php?branch=stable](https://www.sourcemod.net/downloads.php?branch=stable)

wget https://sm.alliedmods.net/smdrop/1.11/sourcemod-1.11.0-git6931-linux.tar.gz && wget https://mms.alliedmods.net/mmsdrop/1.11/mmsource-1.11.0-git1148-linux.tar.gz

Then I extract them both:

tar -xvf sourcemod-1.11.0-git6931-linux.tar.gz && tar -xvf mmsource-1.11.0-git1148-linux.tar.gz


(to be continued...)



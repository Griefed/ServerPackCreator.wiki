# macOS
(By user [whitebear60](https://github.com/whitebear60))

1. Download the latest version of ServerPackCreator from the Releases page: https://github.com/Griefed/ServerPackCreator/releases
 
2. Copy the .jar file to the partent directory of your modpack. Example:
![location](https://i.griefed.de/images/2021/03/05/3biap1.png)
 
3. Open Terminal using Spotlight, Launchpad or by running `Terminal.app` from `/Applications/Utilities` folder
 
4. Change the active directory to the one with ServerPackCreator jar and your modpacks.
![command](https://i.griefed.de/images/2021/03/05/3bi9y1.png)
 
5. Start the initial setup of ServerPackCreator by running it with the command: `java -jar ServerPackCreator-X.X.X.jar` (X.X.X corresponds to the version you downloaded. It will probably be different to the version used in these screenshots.)
 
This will generate the default files of ServerpackCreator and tell you to customize these files before running again. Example for the directory above:
```console
.
├── serverpackcreator.conf
├── logs
│   ├── action.log
│   └── error.log
├── server_files
│   ├── server-icon.png
│   ├── server.properties
│   ├── start-fabric.bat
│   ├── start-fabric.sh
│   ├── start-forge.bat
│   └── start-forge.sh
├── ServerPackCreator.jar
└── Survive Create Prosper 4
    ├── background.gif
    ├── config
    ├── config.json
    ├── defaultconfigs
    ├── manifest.json
    ├── mods
    ├── natives
    ├── packmenu
    ├── scripts
    ├── seeds
    └── server_pack.zip
```
File | Description
---- | ----
serverpackcreator.conf | Configuration file for customization. See [serverpackcreator.conf](https://github.com/Griefed/ServerPackCreator/blob/338dbc0054aa632faecd58748e9f9fa1431b2dcb/src/main/resources/de/griefed/resources/serverpackcreator.conf).
server.properties | Configuration file for the Minecraft server. See [server.properties](https://github.com/Griefed/ServerPackCreator/blob/338dbc0054aa632faecd58748e9f9fa1431b2dcb/src/main/resources/de/griefed/resources/server_files/server.properties). 
server-icon.png | Icon which is displayed in the server browser in Minecraft. See [server-icon.png](https://github.com/Griefed/ServerPackCreator/blob/338dbc0054aa632faecd58748e9f9fa1431b2dcb/src/main/resources/de/griefed/resources/server_files/server-icon.png).
start-fabric.bat | Fabric server start script for windows systems. See [start-fabric.bat](https://github.com/Griefed/ServerPackCreator/blob/338dbc0054aa632faecd58748e9f9fa1431b2dcb/src/main/resources/de/griefed/resources/server_files/start-fabric.bat).
start-fabric.sh | Fabric server start script for linux systems. See [start-fabric.sh](https://github.com/Griefed/ServerPackCreator/blob/338dbc0054aa632faecd58748e9f9fa1431b2dcb/src/main/resources/de/griefed/resources/server_files/start-fabric.sh).
start-forge.bat | Forge server start script for windows systems. See [start-forge.bat](https://github.com/Griefed/ServerPackCreator/blob/338dbc0054aa632faecd58748e9f9fa1431b2dcb/src/main/resources/de/griefed/resources/server_files/start-forge.bat).
start-forge.sh | Forge server start script for linux systems. See [start-forge.sh](https://github.com/Griefed/ServerPackCreator/blob/338dbc0054aa632faecd58748e9f9fa1431b2dcb/src/main/resources/de/griefed/resources/server_files/start-forge.sh).
 
The serverpackcreator.conf file allows you to customize a couple of different things:
 
Variable | Description
-------- | -----------
modpackDir | The path to the directory where your modpack resides in.
clientMods | List of client-side only mods which are to be deleted from the serverpack. You only need to specify the beginning of the filename up, but excluding, the version number. ServerPackCreator checks whether any of the mods which are copied from the modpack to the serverpack start with any strings in this list and, if there's a match, deletes that file from the serverpack.
copyDirs | List for directories which are to be copied to the serverpack. If you specify a world from the `saves`-directory, ServerPackCreator will copy the the specified world to the base directory of the serverpack. In other words, `/saves/MyAwesomeWorld` becomes `/MyAwesomeWorld`.
includeServerInstallation | Whether to install a Forge/Fabric server for the serverpack. Must be `true` or `false`.
javaPath | Path to the Java Installation. On Linux systems use `which java` to find the location of your Java install. On Windows use `where java` and exclude the `.exe`-part.
minecraftVersion | The version of Minecraft for which to install the modloader server.
modLoader | Which modloader to install. Must be either "Forge" or "Fabric".
modLoaderVersion | Specific Modloader version to install the server in the serverpack.
includeServerIcon | Whether to include server-icon.png in your serverpack. Must be `true` or `false`.
includeServerProperties | Whether to include server.properties in your serverpack. Must be `true` or `false`.
includeStartScripts | Whether to include start scripts in your serverpack. Must be `true` or `false`.
includeZipCreation | Whether to create a zip-file of your serverpack, saved in the directory you specified with `modpackDir`. Must be `true` or `false`.
 
With the example above, the settings would look exactly like they are already set in the serverpackcreator.conf (or creator.conf if using older version). Note that modpackDir points at a directory *relative* to the ServerPackCreator.jar. Absolute paths *should* be usable, but are currently untested.
 
Configure the config file to your liking. Double check the path to your Java installation if you intend on having SPC install the modloader-server.
 
6. After you double checked that you've set up your serverpackcreator.conf (or creator.conf if using older version) it is time to run ServerPackCreator again. Simply run `java -jar ServerPackCreator-X.X.X.jar` again (X.X.X corresponds to the version you downloaded. It will probably be different to the version used in these screenshots.)
 
7. ServerPackCreator should now start telling you what it is currently doing. Logging of these actions may be very verbose, depending on which part SPC is currently working on. Should you have configured your config file correctly and should I have released a bug-free version of SPC, it will run until the console says "Done!".  (Depending on the hardware you are running on, this may take some time.)
 
Included in one of the last messages by SPC is the location of your newly generated serverpack.
 
If you've set `includeZipCreation` to true, there will also be a zip-file called `server_pack.zip` in your modpack folder.
 
Please note: The zip file **does not** contain Mojang's minecraft-server.jar. Distributing Mojang's software is against their Terms of Service and End User License Agreement. The zip file *does* however, contain scripts for both Windows and Linux, to download the minecraft-server.jar for your serverpack. That means that Users who download your serverpack simply need to run either of those two scripts and it will download the needed file for their modded Minecraft server.
 
Enjoy!
 
Files after successfully running SPC:
```console
.
├── serverpackcreator.conf
├── logs
│   ├── action.log
│   ├── action.log.1
│   ├── action.log.2
│   ├── action.log.3
│   ├── action.log.4
│   ├── error.log
│   ├── error.log.1
│   ├── error.log.2
│   └── error.log.3
├── server_files
│   ├── server-icon.png
│   ├── server.properties
│   ├── start-fabric.bat
│   ├── start-fabric.sh
│   ├── start-forge.bat
│   └── start-forge.sh
├── ServerPackCreator-1.1.0.jar
└── Survive Create Prosper 4
    ├── background.gif
    ├── config
    ├── config.json
    ├── defaultconfigs
    ├── manifest.json
    ├── mods
    ├── natives
    ├── packmenu
    ├── scripts
    ├── seeds
    ├── server_pack
    └── server_pack.zip
```
 
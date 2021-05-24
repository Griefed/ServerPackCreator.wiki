Welcome to the ServerPackCreator wiki!

# Running ServerPackCreator

## Windows

1. Download the latest version of ServerPackCreator from the Releases page: https://github.com/Griefed/ServerPackCreator/releases

2. Copy the .jar file to the partent directory of your modpack. Example:
![location](https://i.griefed.de/images/2021/03/03/run_windows1.png)

3. Open a command prompt by Shift-Right-Clicking into a free space of the explorer window, followed by a click on "Open command prompt here":
![command](https://i.griefed.de/images/2021/03/03/run_windows2.png)

4. Start the initial setup of ServerPackCreator by running it with the command: `java -jar ServerPackCreator-X.X.X.jar` (X.X.X corresponds to the version you downloaded. It will probably be different to the version used in these screenshots.)

This will generate the default files of ServerpackCreator and tell you to customize these files before running again. Example for the directory above:
```console
.
├── serverpackcreator.conf
├── logs
│   ├── action.log
│   └── error.log
├── server_files
│   ├── server-icon.png
│   ├── server.properties
│   ├── start-fabric.bat
│   ├── start-fabric.sh
│   ├── start-forge.bat
│   └── start-forge.sh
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

5. After you double checked that you've set up your serverpackcreator.conf (or creator.conf if using older version) it is time to run ServerPackCreator again. Simply run `java -jar ServerPackCreator-X.X.X.jar` again (X.X.X corresponds to the version you downloaded. It will probably be different to the version used in these screenshots.)

6. ServerPackCreator should now start telling you what it is currently doing. Logging of these actions may be very verbose, depending on which part SPC is currently working on. Should you have configured your config file correctly and should I have released a bug-free version of SPC, it will run until the console says "Done!".  (Depending on the hardware you are running on, this may take some time.)

Included in one of the last messages by SPC is the location of your newly generated serverpack. 

If you've set `includeZipCreation` to true, there will also be a zip-file called `server_pack.zip` in your modpack folder.

Please note: The zip file **does not** contain Mojang#s minecraft-server.jar. Distributing Mojang's software is against their Terms of Service and End User License Agreement. The zip file *does* however, contain scripts for both Windows and Linux, to download the minecraft-server.jar for your serverpack. That means that Users who download your serverpack simply need to run either of those two scripts and it will download the needed file for their modded Minecraft server.

Enjoy!

Files after successfully running SPC:
```console
.
├── serverpackcreator.conf
├── logs
│   ├── action.log
│   ├── action.log.1
│   ├── action.log.2
│   ├── action.log.3
│   ├── action.log.4
│   ├── error.log
│   ├── error.log.1
│   ├── error.log.2
│   └── error.log.3
├── server_files
│   ├── server-icon.png
│   ├── server.properties
│   ├── start-fabric.bat
│   ├── start-fabric.sh
│   ├── start-forge.bat
│   └── start-forge.sh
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

## macOS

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

## GUI

You want to create a server pack for your modpack, right?

There's a couple things you need to do in order to create a server pack for your modpack:

**1:** Find out whether any mod in your modpack is a clientside-only mod. Those are often mods which only add things to Minecraft which are of a graphical nature, like UI stuff. You need to know whether any mod in your modpack is a clientside-only mod, because having clientside-only mods in your server pack could crash your server unexpectedly.

**2:** Find the modloader, the modloader version and which Minecraft version your modpack is for.

**3:** Consider the folders in your modpack directory which you must inlcude in server pack in order for your server to work. Usually folders like `config` ,`mods` ,`scripts` and so on.

Those are the most important parts in making a server pack, I find.

If you're on WIndows, go to <https://github.com/Griefed/ServerPackCreator/releases/latest> and download `serverpackcreator-X.X.X.exe` and place it somewhere you will remember. If you've on Linux or macOS, download the `serverpackcreator-X.X.X.jar`

The .exe can be started with a regular double click. The .jar needs to be started from the CLI with `java -jar serverpackcreator-X.X.X.jar`.

The first run of ServerPackCreator will create a couple of default files in the directory you started it in. If you plan on including any of these in your server pack, make sure you've customized them to your needs. They're in a directory called `server_files` in the same directory in which you executed `ServerPackCreator-X.X.X.jar` or `ServerPackCreator-X.X.X.exe` and will contain the following files which you can customize to your hearts content:

**1.** `server.properties` 

**2.** `server-icon.png`

**3.** `start-fabric.bat` and `start-fabric.sh`

**4.** `start-forge.bat` and `start-forge.sh`

Once the ServerPackCreator window opened, you need to fill in all the information you gathered in the previously mentioned steps 1 to 3 into the designated textfields. 
From top to bottom:

**1:** You will also need to configure ServerPackCreator to point at the directory your modpack files are in. Click the folder icon on the right hand side to the first textfield, which will open your file explorer so you can browse to and select your modpack directory.

**2:** Enter the list of clientside-only mods for your modpack into the second textfield.Every entry must be separated by a "," and NOT contain special characters such as [ \] ( ) \ / ; 

**3:** Enter the list of folders of your modpack which need to be included in your server pack. Every entry must be separated by a "," and NOT contain special characters such as [ \] ( ) \ / ;

**4:** If you are not sure where your java installation is located at, you can leave it blank and ServerPackCreator will try to determine said path by itself. 

**5:** Enter the Minecraft version your modpack runs in

**6:** Enter the modloader your modpack runs with. Must be either Forge or Fabric. Other modloaders are not supported.

**7:** Enter the version of the modloader your modpack uses.

Last but not least, checkboxes:

**"Install modloader server in server pack?"** Does what it says on the tin. Whehter to install the Forge/Fabric server for the version you specified.

**"Include server-icon.png in server pack?"** Whether to include a custom server-icon.png in your server pack.

**"Include server.properties in server pack"** Whether to include a custom server.properties in your server pack.

**"Include start scripts in server pack?"** Whether to include custom start scripts for your server pack.

**"Create ZIP-archive of server pack?"** Whether ServerPackCreator should create a zipped archive of your server pack.

After you've customized and configured everything to your liking, click the button on the bottom. ServerPackCreator will check your configuration for errors and start generating your server pack should no errors be detected. When the server pack is finished, a prompt will open which will ask you whether you want to browse your newly created server pack in your file explorer. 

That's pretty much it! Sounds like a lot, but honestly, all the stuff you need to do in order to configure ServerPackCreator you pretty much need to do anyway if you want to create a server pack. 

Have fun!
You wanted to create a server pack for your modpack, right?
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
Though Minecraft: Java edition now includes Realms to easily and seamlessly host your own Minecraft world for multiplayer at a nominal fee, there is still support for you to create and host your own server at no cost. 

This guide will go through the steps to set up a Minecraft server for the first time, and some of the helpful commands to administrate your server.

# Prerequisites
To get started you will need: 
* A Mojang account and license to play Minecraft: Java Edition.
* A Mac running MacOS Mojave or newer (Java 17 contains compatibility issues with MacOS 10.14.5 and earlier).
* Installed Minecraft Java Edition

# Download the Minecraft Server Files.

Download the latest version Minecraft server located [here](https://www.minecraft.net/en-us/download/server). Once the download is complete, locate the **server.jar** file in your **Downloads** folder and drag and drop it to your **Desktop**.
* Create a new Folder on your Desktop and name it "Minecraft Server." Then, drag and drop the server.jar into the new "Minecraft Server" folder.

You will now need to open the *Terminal* app on your mac to finish the Minecraft server download process. 
* On your keyboard hit **Cmd** + the space bar to open **Spotlight**. Type in "Terminal" and hit **Enter** to use spotlight search to open Terminal.
* In terminal run the following commands to navigate to the correct directory and run the server.jar file:
  * `cd desktop`
  * `cd "Minecraft Server"`
  * `java -jar server.jar`

Running the last command prompts MacOS to display a pop-up window to allow permission for the server.jar file to access files on your desktop. Select **OK**.
The terminal window will now run server.jar and begin downloading server files to the "Minecraft Server" folder on your desktop. This process will be halted after a short time, and the terminal window will display an error message that states, `Failed to to load eula.txt` and instruct you to accept the Minecraft End-User License Agreement (EULA).
* Navigate to the "Minecraft Server" folder and locate the eula.txt file.
* Double click the file to open it with Text Edit.
* Once you have read the EULA, change the last statement from `eula=false` to `eula=true`
* Save the file using **Cmd** + **S** on your keyboard, and close the text file. 

Return to your terminal window and run the same command again, `java -jar server.jar` to continue downloading the server files. 

Running this command will then open the Minecraft Server console window, and will begin the world generation.

# Port Forwarding
In order for other non-local players to connect to your Minecraft server, you will need to forward a port. This allows players outside your local area network (LAN) to connect to your IP addresses. To do this you will need to login to your router using the instructions below: 

## Locate Your Local IP Address
Your computer has multiple IP addresses, the two you will need for this step are your local/internal and router IP address. 
* Navigate to the **System Settings** app on your Mac.
* Select **Network** in the left rail.
* On the network you are connected to you, select **Details** to the right of the network name.
* In the left rail, select TCP/IP.
* Take note of the addresses labeled, **IP Address** (your local/internal IP) and **Router**

## Login to Your Router
* Open your web browser and type the router IP address you found in the previous steps into the URL bar.
* use the prompt to Login to your router using your router credentials (This is different than your Network name and password). If this is your first time logging in to your router, the username by default is usually `admin` and the password is either `password` or `admin`.

Each router interface is different and I recommend searching for instructions for your specific model/brand of router, but in general you will be searching for advanced settings, and a section labeled port forwarding.

Once you have found the settings for port forwarding, set the external and internal ports to `TCP/UDP: 25565` (The port used for Minecraft: Java Edition), and set the Internal IP address to the local/internal IP you found in your MacOS System Settings. 

Save the changes and logout of your router.

# Server Properties 
The server properties file contains all the settings for your server, including game difficulty, world seed and your server IP to run the server from. There are a lot of options to configure here, but for now you will just need to input the correct server IP to enable others outside of your local network to join your multiplayer world.

You will first need to find your external IP address, this is different than the ones you found in the system settings.

**Note**: If you have players connected on computers using the same network that you are running the server from, they will login to the sever using your local/internal IP address.
* To find your external IP address, use [IP Chicken](https://www.ipchicken.com/) to find your IP Address and copy that IP displayed on the page to your clipboard. 
* Navigate to the "Minecraft Server" folder on your desktop, and locate the **server.properties** files. 
* Right click the file and select **Edit**.
* Locate `server-ip=` and enter in your IP address, e.g. `server-ip=[your IP address]`
* Save and close the file.

The server is now ready to run, using the **start.bat** file in the "Minecraft Server" folder, and players can start connecting to play online.

# Helpful Server Commands
Below is a list of helpful commands to know as the server admin:

|Command|Description|
---|---
|`/op [player name]`|Gives user Admin privileges|
|`/list`|List all active players on the server|
|`/ban [player name]`|Ban player from your sever|
|`/ban-ip [Player IP address]`|Bans player based on their IP address from your server]
|`/kick [Player name]`|Kick player from your server|
|`/difficulty [Peaceful/Easy/Normal/Hard]`|Change world difficulty|
|`/defaultgamemode [Creative/Survival/Adventure]`|Changes the default gamemode for your server world.
|`/help`|list of server commands|





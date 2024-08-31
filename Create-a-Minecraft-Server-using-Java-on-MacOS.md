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

In order to 

# Server Properties 
The server properties file contains all the settings for your server, including game difficulty, world seed and fields to configure your server IP and Ports to run the server from. There are a lot of options to configure here, but for now you will just need to input the correct server IP and port to enable others outside of your local network to join your multiplayer world.

In the "Minecraft Server" folder, locate the **server.properties** files. 
* Right click the file and select **Edit**.



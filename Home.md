## Configure and Install Nvidia Drivers
1. To open a Terminal window, press Ctrl + Alt + T.
1. To add the ppa to your system, enter the following command: <pre><code>sudo add-apt-repository ppa:graphics-drivers/ppa</code></pre>
1. Enable 32-bit architecture: <pre><code>sudo dpkg --add-architecture i386</pre></code>
1.  Update all packages: <pre><code>sudo apt update</pre></code>
1. Install the newest Nvidia driver: <pre><code>sudo apt install nvidia-driver-440 libnvidia-gl-440 libnvidia-gl-440:i386</pre></code>
1. Install Vulkan libraries: <pre><code>sudo apt install libvulkan1 libvulkan1:i386</pre></code>
1. Reboot your system: <pre><code>reboot</pre></code>

## Install Wine and Dependencies
1. Get the Wine key: <pre><code>wget -nc https://dl.winehq.org/wine-builds/winehq.key</pre></code>
1. Add the key to your system: <pre><code>sudo apt-key add winehq.key</pre></code>
1. Add the Wine repo to your system: <pre><code>sudo apt-add-repository 'deb https://dl.winehq.org/wine-builds/ubuntu/ eoan main'</pre></code>
1. Update your system: <pre><code>sudo apt-get update</pre></code>
1. Install the latest stable version of Wine: <pre><code>sudo apt-get install --install-recommends wine-stable</pre></code>
1. Check your Wine version: <pre><code>wine --version</pre></code>
1. If you receive a message that says you don't have Wine installed or a “Packages have unmet dependencies” error, execute following command:<pre><code>sudo apt-get install --install-recommends winehq-stable wine-stable wine-stable-i386 wine-stable-amd64</pre></code>
1. Install requisite libraries: <pre><code>sudo apt-get install libgnutls30:i386 libldap-2.4-2:i386 libgpg-error0:i386 libxml2:i386 libasound2-plugins:i386 libsdl2-2.0-0:i386 libfreetype6:i386 libdbus-1-3:i386 libsqlite3-0:i386</pre></code>
1. Open the Wine configuration tool to initialize the C drive and adjust settings as needed: <pre><code>winecfg</pre></code>

## Install Lutris
1. Add the Lutris repo to your system: <pre><code>sudo add-apt-repository ppa:lutris-team/lutris</pre></code>
1. Update your system: <pre><code>sudo apt-get update</pre></code>
1. Install Lutris: <pre><code>sudo apt-get install lutris</pre></code>

## Configure Lutris Runners
1. Open Lutris. 
1. Select the Settings icon next to **Runners**.
1. Near the bottom of the window, install **Wine** (if necessary) and **Wine Steam** for Windows games.
1. Lutris may prompt you to install some libraries needed for Steam. Install the libraries.
1. Press the Refresh button to view all installed runners.
1. Close the **Runners** window.
1. For each runner, select the Configure icon. Switch on **DXVK** and **D9VK**, then press **Save**.<br>*Note:* Unless absolutely necessary, do not switch on **Enable Esync**. This setting is known to cause players to be banned in multiplayer mode.


## Install Steam Games
1. In the main Lutris window, press the Run button next to **Wine Steam**. 
1. After Steam updates, log in to your account. 
1. Download and install games from the Steam client.
1. In Lutris, press the Add button and select **Import Games**.
1. Select the Steam for Windows icon.
1. Select the game that you want to import.
1. Press **Import games**.


## Install Battlenet
1. Install Battlenet dependencies:<pre><code>sudo apt-get install libgnutls30:i386 libldap-2.4-2:i386 libgpg-error0:i386 libsqlite3-0:i386</pre></code>
1. Download the Blizzard Battle.net app for Windows.
1. In **Downloads**, right-click **Battle.net-Setup.exe** and select **Open with Wine Windows Program Loader**.
1. When the app opens, log in and install a game.

## Add Battlenet and Games to Lutris
1. In Lutris, press the Add button and select **Add Games**.
1. In **Name**, name the application. For example, *Battle.net*.
1. In **Runner**, select **Wine**.
1. Go to the **Game Options** tab. In **Executable**, select **Browse**.
1. Go to your program file. Default is **.wine > drive_c > Program Files (x86) > *Your-program-folder***.<br>*Note:* If you can’t see your Wine folder, select the Menu icon, then select **Show Hidden Files**.
1. Select the executable to run. For example, **Battle.net.exe**.<br>*Note:* For games with both .exe and launcher.exe files, select the .exe file.
1. Go to the **Runner Options** tab. Switch on **Enable DXVK** and **Enable D9VK**. <br>*Note:* Unless absolutely necessary, do not switch on **Enable Esync**. This setting is known to cause players to be banned in multiplayer mode.
1. Press **Save**.

## Troubleshooting

**Jumping screen, blurriness**: Increase your refresh rate. In Ubuntu, go to **Settings  > Devices > Displays** and set the **Refresh Rate** to a higher value.

**Battlenet installs and runs with Wine Windows Program Loader, but it won’t run from Lutris and games won’t launch**: The issue is likely video drivers. Try uninstalling and reinstalling video drivers, then restart your system. Refer to "Fix an Nvidia Driver Conflict".

### Fix an Nvidia Driver Conflict

1. Remove the ppa: <pre><code>sudo apt-add-repository -r ppa:graphics-drivers/ppa</pre></code>
1. Add the ppa: <pre><code>sudo apt-add-repository ppa:graphics-drivers/ppa</pre></code>
1. Install a lower driver: <pre><code>sudo apt install nvidia-driver-435</pre></code>
1. Update the system: <pre><code>sudo apt update</pre></code>
1. Reboot the system: <pre><code>reboot</pre></code>
1. Install the newest Nvidia packages: <pre><code>sudo apt install libnvidia-gl-440 libnvidia-gl-440:i386</pre></code>
1. Update the machine: <pre><code>sudo apt update</pre></code>
1. Ensure that your system has the correct drivers: <pre><code>nvidia-smi</pre></code>

## Resources
Instructions for installing video drivers for common distros/versions: https://github.com/lutris/lutris/wiki/Installing-drivers 

Instructions for installing Wine dependencies for Lutris for common distros/versions: https://github.com/lutris/lutris/wiki/Wine-Dependencies 

Instructions for installing Blizzard App dependencies: https://github.com/lutris/lutris/wiki/Game:-Blizzard-App 

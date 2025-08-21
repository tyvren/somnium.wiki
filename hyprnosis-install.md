**The hyprnosis installer is a set of bash scripts that preconfigure the hyprland environment with a single command. This section of the wiki walks through this install in more detail.**

After completing your fresh arch linux installation and have the multilib repo added, follow the steps below to install hyprnosis. If you need help connecting to wifi, visit the wifi section of the wiki to get connected before beginning.

1. Once logged into arch with the new user account you created, enter this into your terminal to start hyprnosis: 

*     bash <(curl -sL https://raw.githubusercontent.com/steve-conrad/hyprnosis/main/boot.sh)

2. Enter your sudo password. You will be prompted a few times in the beginning of the installation.

3. Enter your username. This is collected to configure your bash profile for hyprland to load your user profile automatically each time the pc boots.

4. Select a GPU driver. After a few seconds of the script running it will stop and prompt you to select a GPU driver using the 1(AMD) 2(NVIDIA) or 3(Skip) keys to select the driver for your system. This includes all of the packages necessary to make steam function out of the box with most games.

**PRO TIP** - You will encounter some yes/NO prompts during the script execution. Press the Enter key to accept them and progress through the script

The setup should now be complete and hyprland is installed and fully configured!

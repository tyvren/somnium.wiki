**The hyprnosis installer is a set of bash scripts that preconfigure the hyprland environment with a single command. This section of the wiki walks through this install in more detail.**

After completing a fresh arch linux installation follow the steps below to install hyprnosis. If you need help connecting to wifi, visit the wifi section of the wiki to get connected before beginning or else this command will fail to run.

1. Once logged into arch with the new user account you created, enter this into your terminal to start hyprnosis: 

*     bash <(curl -sL https://raw.githubusercontent.com/steve-conrad/hyprnosis/main/boot.sh)

2. Enter your sudo password. You will be prompted a few times in the beginning of the installation.

3. Enter your username. This is collected to configure your bash profile for hyprland to load your user profile automatically each time the pc boots.

4. Select your GPU type to install necessary packages. This includes some necessary to make steam function out of the box with proton supported games.

Wait for the process to complete and you will be greeted by Hyprlock, which will be your new login and lock screen for Hyprland. Enter your user account password to log in and start using Hyprland!

--------------------------------------------------------------------------------------------------------------------------------------

**If the AUR is down and the setup fails for any reason, try to re-run the install command again. You may need to delete the hyprnosis config and re-run the install command again if it says it already exists here ~/.config/hyprnosis**

Command to remove hyprnosis config: sudo rm -r ~/.config/hyprnosis

**The somnium installer is a set of bash scripts that preconfigure a hyprland environment with a single command. This section of the wiki walks through this install in more detail.**

After completing a fresh arch linux installation follow the steps below to install somnium. If you need help connecting to wifi, visit the wifi section of the wiki to get connected before beginning or else this command will fail to run.

1. Once logged into arch with the new user account you created, enter this into your terminal to start somnium: 

*     bash <(curl -sL https://raw.githubusercontent.com/tyvren/somnium/main/boot.sh)

2. Enter your sudo password to begin the install. This will launch the installer script.

3. Enter your username. This is collected to configure your bash profile for hyprland to load your user profile automatically each time the pc boots.

4. Enter your admin password again, this is to install Yay AUR helper which is required for some packages.

5. The installation will continue to install all remaining packages and configurations.

6. When the installation is finished, press yes to restart your PC.


--------------------------------------------------------------------------------------------------------------------------------------

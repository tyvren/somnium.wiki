**The hyprnosis installer is a set of bash scripts that preconfigure the hyprland environment with a single command. This section of the wiki walks through this install in more detail.**

After completing your fresh arch linux installation and have the multilib repo added, follow the steps below to install hyprnosis:

1. Once logged into arch, enter this into your terminal to start hyprnosis: 

*     bash <(curl -sL https://raw.githubusercontent.com/steve-conrad/hyprnosis/main/boot.sh)

2. Enter your sudo password. You will be prompted a few times in the beginning of the installation.

3.Enter your username. This is collected to configure your bash profile for autologin.

4. Select a GPU driver. After a few seconds of the script running it will stop and prompt you to select a GPU driver using the 1(AMD) 2(NVIDIA) or 3(Skip) keys to select the driver for your system. This includes all of the packages necessary to make steam function out of the box with most games.

5. Fan sensor detection - later in the script you will be prompted to run a sensor detection to scan your system for fan headers. It is recommended to run this step for coolercontrol to work fully and give you access to all of your fan headers, temp sensors etc. Typically you will press enter through all of the prompts to scan the sensors. This utilizes lm_sensors which is needed to use come hardware monitoring utilities. https://wiki.archlinux.org/title/Lm_sensors

**PRO TIP** - You will encounter some yes/NO prompts during the script execution. Press the Enter key to accept them and progress through the script. This goes for the fan sensor detection as well, you do not need to type out "yes" or "y" to accept any of these prompts.

The setup should now be complete and hyprland is installed and fully configured!

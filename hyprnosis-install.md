The hyprnosis installer is a set of bash scripts that preconfigure the hyprland environment with a single command. This section of the wiki walks through this install in more detail.

After completing your fresh arch linux installation and have the multilib repo added, follow the steps below to install hyprnosis:

1. Log into Arch with the new user account you created.

2. Enter this into your terminal to start hyprnosis: bash <(curl -sL https://raw.githubusercontent.com/steve-conrad/hyprnosis/main/boot.sh)

3. Enter your sudo password. You will be prompted a few times in the beginning of the installation.

4. Select a GPU driver. After a few seconds of the script running it will stop and prompt you to select a GPU driver using the 1(AMD) 2(NVIDIA) or 3(Skip) keys to select the driver for your system. This includes all of the packages necessary to make steam function out of the box with most games.

5. Fan sensor detection - later in the script you will be prompted to run a sensor detection to scan your system for fan headers. This part is optional and does not need to be run here, but typically you will press enter through the prompts to scan the sensors it asks for to complete this step. This utilizes lm_sensors which is needed to use come hardware monitoring utilities. https://wiki.archlinux.org/title/Lm_sensors

6. Hyprland autologin will be the last prompt before entering your new hyprland environment. This step has you enter your current username so the bash profile can be updated to configure autologin for your system. Hyprlock then takes over on boot to add an additional layer of security.

The setup should now be complete and hyprland is installed and fully configured!

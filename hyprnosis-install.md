**The hyprnosis installer is a set of bash scripts that preconfigure a hyprland environment with a single command. This section of the wiki walks through this install in more detail.**

After completing a fresh arch linux installation follow the steps below to install hyprnosis. If you need help connecting to wifi, visit the wifi section of the wiki to get connected before beginning or else this command will fail to run.

1. Once logged into arch with the new user account you created, enter this into your terminal to start hyprnosis: 

*     bash <(curl -sL https://raw.githubusercontent.com/tyvren/hyprnosis/main/boot.sh)

2. Enter your sudo password to begin the install. This will launch the installer script.


<img width="918" height="528" alt="2025-11-21-212119_hyprshot" src="https://github.com/user-attachments/assets/a58b6f45-d69a-41bd-a4c9-d722c7fdf039" />


3. Enter your username. This is collected to configure your bash profile for hyprland to load your user profile automatically each time the pc boots.


<img width="984" height="496" alt="2025-11-21-212140_hyprshot" src="https://github.com/user-attachments/assets/37933607-994b-48e2-94da-55b27dc92c11" />


4. Enter your sudo password again, this is to install Yay AUR helper which is required for some packages.

 
<img width="970" height="405" alt="2025-11-21-212223_hyprshot" src="https://github.com/user-attachments/assets/9038a1b8-e25b-4bc7-9404-87007ce3818b" />


5. The installation will continue to install all remaining packages and configurations.


<img width="1030" height="880" alt="2025-11-21-212315_hyprshot" src="https://github.com/user-attachments/assets/2b3d5226-3b48-49ad-a9dc-0b94ad77ebbe" />


6. When the installation is finished, press yes to restart your PC.


<img width="969" height="555" alt="2025-11-21-212939_hyprshot" src="https://github.com/user-attachments/assets/3ef704ce-ad18-4d99-ab8e-137d104e4e61" />

Enjoy hyprnosis!

--------------------------------------------------------------------------------------------------------------------------------------

**If the AUR is down and the setup fails for any reason, try to re-run the install command again. You will need to delete the hyprnosis config first if it says it already exists: ~/.config/hyprnosis**

Command to remove hyprnosis config: sudo rm -r ~/.config/hyprnosis

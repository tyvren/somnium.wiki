Using the archinstall script is the easiest way to set up a new arch system. There are many benefits to doing this part manually rather than using this script, but that's not the point of somnium, which is to make it easy to get into using arch and hyprland. 

The full arch install guide can be found here: https://wiki.archlinux.org/title/Installation_guide

Prerequisites: A bootable installer with the latest archiso image; **Secureboot must be disabled** in your UEFI. This is mandatory for systemd to be your bootloader. https://wiki.archlinux.org/title/Unified_Extensible_Firmware_Interface/Secure_Boot

1. Boot to the installer, once you hit the terminal type archinstall and hit enter to start the script

2. Select the options below for archinstall. Multilib repository is required for the hyprnosis script to work and is easiest to add now

**Bootloader**
*     Set to Systemd-boot - this should be default (necessary for somnium functionality that uses systemd)

**Mirrors and Repositories**
*     Region: choose your region
*     Enable: Multilib (under Optional Repositories)

**Disk Configuration**
*     Partitioning: Use best effort
*     Filesystem: btrfs
*     Subvolume layout: Default
*     Compression: Enabled

**Authentication**
*     Set hostname
*     Set root password
*     Create user account
*     Grant sudo (superuser) access

**Applications**
*     Audio: pipewire

**Network Configuration**
*     Use NetworkManager

**Timezone**
*     Set your default timezone

3. Once prompted to chroot into the system you can select No, then reboot your system and log into arch with the user account you created during archinstall

4. Follow the install or quickstart guide to install somnium
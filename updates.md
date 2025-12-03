**Arch updates:**

View best practices for arch system maintenance here: https://wiki.archlinux.org/title/System_maintenance#Upgrading_the_system

**Arch** packages can be updated using sudo pacman -Syu or via the update menu.

**AUR** packages can be updated using yay -Syu or via the update menu.

**Hyprnosis** updates can be run using the update menu. This will pull the latest from the repo and apply some config updates.


**Common issues:**


**error: failed to synchronize all databases (unable to lock database)**
- Ensure pacman is not running and remove the db.lck file: **sudo rm /var/lib/pacman/db.lck**


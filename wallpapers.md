hyprnosis uses **Hyprpaper** for wallpapers. The main menu has a Wallpaper section which looks at any folder in the default wallpapers directory and let's you select an image file to apply to hyprpaper and hyprlock automatically. 

The wallpapers directory is located in **~/.config/hyprnosis/wallpapers** and it is recommended to add new wallpapers under a sub-folder within this folder. The default folders are named after each theme and tie into other scripts within the ecosystem. You are welcome to add your own folders to this location to link them into the wallpaper menu and random wallpaper changer.

**Hyprpaper config -** ~/.config/hypr/hyprpaper.conf

**Hyprlock config -** ~/.config/hypr/hyprlock.conf

* **Cycle between wallpapers using SUPER_SHIFT+T** - this will change to another random wallpaper within your current theme's wallpaper directory and applies to hyprpaper and hyprlock configs.

* **Add new wallpapers to an existing theme** - add the image files directly to an existing theme folder following the hyprnosis wallpapers path above.

* **Add a new wallpaper outside of a theme folder** - edit hyprpaper.conf and update the file paths to match where your wallpaper image is saved. You will need to reload hyprpaper to get it to apply using this command if you go the manual route: **hyprctl hyprpaper reload**

**Keep in mind that if you apply a new theme using the theme selector, your config changes will be overwritten. It is recommended to back up any config files you update in an alternate location such as your own Theme folder.**


If you are interested in using .mp4 files as live wallpapers check out mpvpaper which comes preinstalled. https://github.com/GhostNaN/mpvpaper
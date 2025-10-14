hyprnosis uses **Hyprpaper** for wallpapers. The hyprnosis main menu has a Wallpaper section which looks for any folder within the wallpapers directory and let's you automatically apply it. The wallpapers folder is located in **~/.config/hyprnosis/wallpapers** and it is recommended to add new wallpapers under a sub-folder within this directory. The default folders are named after each theme and tie into other scripts within the ecosystem. You are welcome to add your own folders to this location to link them into the existing menus.

**Hyprpaper config - ~/.config/hypr/hyprpaper.conf**
**Hyprlock config - ~/.config/hypr/hyprlock.conf**

* **Cycle between wallpapers using SUPER_SHIFT+T** - this will change to another random wallpaper within your current theme's wallpaper directory and applies to hyprpaper and hyprlock configs.

* **Add new wallpapers to an existing theme** - add the image files directly to an existing theme folder following the hyprnosis wallpapers path above. Any folders and files stored here will become available in the wallpaper menu which can automatically apply the wallpaper.

* **Add a new wallpaper outside of a theme folder** - edit hyprpaper.conf and update the file paths to match where your wallpaper image is saved. You will need to reload hyprpaper to get it to apply using this command: **hyprctl hyprpaper reload**

**Keep in mind that if you apply a new theme using the theme selector, your config changes will be overwritten. It is recommended to back up any config files you update in an alternate location such as your own Theme folder.**


If you are interested in using .mp4 files as live wallpapers check out mpvpaper which comes preinstalled. https://github.com/GhostNaN/mpvpaper
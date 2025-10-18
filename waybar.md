Waybar is the status bar used in hyprnosis and is highly customizable.

Config files for waybar are located here by default: ~/.config/waybar

hyprnosis uses a single config.jsonc file that handles the settings for all theme bar layouts. Local waybar configs are swapped out when using the theme switcher script, so be aware when making changes to these files if you decide to change themes later. CSS files are used to control the visual aspects of waybar like the colors, shapes and size of modules within the bar.

**Add additional modules to your bar:**

* Open the waybar config.jsonc file here ~/.config/waybar - currently enabled modules are found under the modules-left, modules-center, and modules-right sections which controls their location on the bar.

* Below the modules-left, right center sections which control the layout are the settings for each module. You can find additional unused modules in the default config such as "cpu" which can display CPU temps. Add the name of the module to either the modules-left, center, or right sections in the config and reload waybar to see it apply.

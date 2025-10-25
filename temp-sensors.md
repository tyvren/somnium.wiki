Majority of the time the temp sensors will work by default, but with some AMD Ryzen X3D CPUs, they require the k10temp modules to be loaded to see the sensor. This will result in waybar showing the incorrect temp if you have that module enabled in your config. 

More info about sensors can be found here: https://wiki.archlinux.org/title/Lm_sensors

**the hyprnosis tui has a tool to help you configure this setting automatically**

**How to manually update waybar and show the correct CPU temp**

1. Run the modprobe command **sudo modprobe k10temp** to ensure the sensors are active. This unfortunately does not persist after rebooting.
2. Run the command below to view all of the hwmon folders related to each sensor and find the one for k10temp.
- for d in /sys/class/hwmon/hwmon*/name; do echo "$d: $(cat "$d")"; done
3. Update the waybar config ~/.config/waybar/config.jsonc in the "tempurature" section. Set the "hwmon-path" to the correct hwmon path for your k10temp sensor.

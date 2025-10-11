Majority of the time the temp sensors will work by default, but with some AMD Ryzen X3D CPUs, they require the k10temp modules to be loaded to see the sensor. This will result in waybar showing the incorrect temp. 

More info about sensors can be found here: https://wiki.archlinux.org/title/Lm_sensors

If waybar's temp module is showing the incorrect CPU temp run this command to enable the sensor: 

- sudo modprobe k10temp

**the sensor will need to be re-enabled each boot**


**How to update waybar and show the correct CPU temps**

1. Run the modprobe command above to ensure the sensors are active.
2. Run the command below to view all of the hwmon folders related to each sensor and find the one for k10temp.
- for d in /sys/class/hwmon/hwmon*/name; do echo "$d: $(cat "$d")"; done
3. Update the waybar config ~/.config/waybar/config.jsonc in the "tempurature" section. Set the "hwmon-path" to the correct hwmon path for your k10temp sensor.

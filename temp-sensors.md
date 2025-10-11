Majority of the time the temp sensors will work by default, but with some AMD Ryzen X3D CPUs, they require the k10temp modules to be loaded to see the sensor.

If waybar's temp module is showing the incorrect CPU temp run this command to enable the sensor: 

sudo modprobe k10temp

**the sensor will need to be re-enabled each boot**

I will script in a fix for this in the future.
**When booting to the arch install iso you may need to connect to a wireless network if an ethernet connection is not present.**

**In this example I use my network device wlan0 in some of the commands. Use station list to find your device name and replace "wlan0" if yours is different.**

**During Arch Setup enter these commands:**
1. iwctl - *enters the connection utility built into arch iso*

2. station list - *shows the name of your network devices*

3. station wlan0 get-networks - *lists available networks*

4. station wlan0 connect SSID_NAME - *connect to your wireless network*

5. enter your network password when prompted, once connected type "quit" to exit the utility and run archinstall

**After arch install - this step uses the network manager cli installed during the arch setup:**
1. nmcli device wifi list - *shows available networks*
2. nmcli device wifi connect SSID_NAME --ask - *connects to your network and prompts for password*
3. enter your network password to connect to your network, once connected you can start the hyprnosis install


If you are having issues connecting to the network you used with nmcli during the setup after reaching the OS you will need to remove that saved connection:

Verify the network is saved: 
* nmcli connection show

Delete the saved network: 
* nmcli connection delete UUID
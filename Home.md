Welcome to the bebop_autonomy wiki!
cd catkin_ws/src/

git clone https://github.com/AutonomyLab/bebop_autonomy.git

`cd ..`

`rosdep install --from-paths src --ignore-src`

### Connecting the Parrot Bebop Drone to a Router (Multiple Bebop's)
參考https://github.com/tnaegeli/multiple_bebops
* press the on/off button 4 times.

`ifconfig`

出現 usb0 
* `sudo apt-get install android-tools-adb`
* `adb connect 192.168.43.1:9050`
* `adb shell mount -o remount,rw /`
* quickinstall
* `cd '/home/joseph/Documents/multiple_bebops-master-2' `
* 修改 shortpress_3.sh

> Set the SSID, Password and IP

> SSID=XXX_AP	# Change this to your SSID

> PW=XXXXX 		# Change this to the password of your wifi network

> IP=192.168.0.X 	# Change this to the desired Bebop IP	
 
* `. copy_files.sh`

* 參考 copy_files.sh
* `adb push shortpress_3.sh /bin/onoffbutton/shortpress_3.sh`

`adb shell`

`exit`

* `roslaunch bebop_driver bebop_node222.launch`
* `roslaunch bebop_driver bebop_nodelet222.launch`
* `roslaunch bebop_tools bebop_nodelet_iv.launch`
* `roslaunch bebop_tools joy_teleop.launch`
* `roslaunch bebop_tools joy_teleop_multiple.launch`
Welcome to the bebop_autonomy wiki!
cd catkin_ws/src/

git clone https://github.com/AutonomyLab/bebop_autonomy.git

`cd ..`

`rosdep install --from-paths src --ignore-src`

http://bebop-autonomy.readthedocs.io/en/latest/installation.html
* `sudo apt-get install build-essential python-rosdep python-catkin-tools`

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
### Bebop 2 Firmware Downgrade
主要參考 https://www.youtube.com/watch?v=3zoXRJzL76A
參考 https://www.youtube.com/watch?v=xzqOPS_nmi0
1. turn on Bebop 2 by pressing power button, then open telnet port by press power button 4 times
2. type telnet 192.168.42.1 and press enter
3. type mount -o remount,rw / and  press enter
4. type vi /bin/updater/dgwl.text and press enter
5. press "i" 
6. scroll to the end of last line and press enter
7. add two new lines with "4.0.5" and "4.0.6"
8. press ESC
9. type :wq then press enter
10. Open Filezilla and where it says Host type in 192.168.42.1 
press enter and it will connect to Bebop 2
11. now find your firmware on Laptop/PC and drag an drop it to the folder on the right that says internal_000
12. once it has finished transfering to the bebop close Filezilla 
13. open Command Promt again and type telnet 192.168.42.1 press enter should connect to Bebop 2 again
14. type /bin/updater/updater_scan.sh /data/ftp/internal_000 and press enter and it will transfer firmware to updater
15. reboot the Bebop 2 and wait for it to update itself
16. do a factory reset of Bebop 2 by holding the power button until it resets.
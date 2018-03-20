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

* `adb connect 192.168.43.1:9050`
* `adb shell mount -o remount,rw /`

`cd '/home/joseph/Documents/multiple_bebops-master-2' `

參考 copy_files.sh

`adb push shortpress_3.sh /bin/onoffbutton/shortpress_3.sh`


`adb shell`

`exit`
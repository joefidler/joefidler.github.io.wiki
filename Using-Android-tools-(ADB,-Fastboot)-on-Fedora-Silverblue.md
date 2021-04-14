# Using Android tools (ADB, Fastboot) on Silverblue

### Create a toolbox and install the Android package
Created a toolbox called android, and then installed the android tools into it

`toolbox create --container android  ` 

`toolbox enter android`

`sudo dnf install android-tools`

`exit`

* At this point you may need to stop and start the toolbox 

`podman container list`       (to get the id of the toolbox's container) 

`podman stop toolbox_container_id`

`podman start toolbox_container_id`
 
### Download and install the Google tools into the toolbox
   
` toolbox enter android  `   (if you are not already there)

 `wget https://dl.google.com/android/repository/platform-tools-latest-linux.zip`

` unzip platform-tools-latest-linux.zip`

 `sudo cp -v platform-tools/adb platform-tools/fastboot platform-tools/mke2fs* platform-tools/e2fsdroid /usr/local/bin`

### setup udev rules
On host Silverblue (i.e. outside the toolbox) we setup the udev rules, a one time setup but may have to be updated occasionally

`git clone https://github.com/M0Rf30/android-udev-rules.git`

`cd android-udev-rules`

`sudo cp -v 51-android.rules /etc/udev/rules.d/51-android.rules`

`sudo chmod a+r /etc/udev/rules.d/51-android.rules`

`sudo groupadd adbusers`

`sudo usermod -a -G adbusers $(whoami)`

`sudo systemctl restart systemd-udevd.service`

### ADB

adb works with the phone's OS or recovery, fastboot works with the phone's bootloader. No sudo required!

`toolbox enter android`

`adb kill-server`  (to reset things a bit)

`adb devices`    (try things out - make sure that you grant ADB permission on your phone when it asks)

### More information:

https://discussion.fedoraproject.org/t/how-to-use-adb-android-debugging-bridge-on-silverblue/2475

https://github.com/M0Rf30/android-udev-rules#installation

https://wiki.lineageos.org/adb_fastboot_guide.html#setting-up-adb


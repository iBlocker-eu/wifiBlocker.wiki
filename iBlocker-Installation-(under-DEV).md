**iBlocker Installation Steps**

1. Download Raspberry Pi OS (32-bit) Lite (Minimal image based on Debian Buster - [Download](https://www.raspberrypi.org/downloads/raspberry-pi-os/)  )  and flash it to microSD card (**min 4GB, Class 10**), using **Win32DiskImager** on Windows or **Etcher** for Linux.
Or in Linux, write img on a new SD card via dd command (format card before): **sudo dd if=2020-08-20-raspios-buster-armhf-lite.img of=/dev/sdb bs=4M** in case microSD card is detected as /dev/sdb, or /dev/mmcblk0
* after card is ready, create an empty file named **ssh** in boot - to enable ssh on Pi.

2. As user pi, ssh to Pi4 then create folder:   **mkdir /tmp/IB**

3. **sudo wget https://www.2transfer.eu/iblocker/installer.sh -P /tmp/IB**

4. **sudo chmod 755 /tmp/IB/installer.sh**

5. **sudo /tmp/IB/installer.sh**

After installation is finished (Pi3/Pi4 reboot), **iBlocker_ Wifi (SSID)** would be available; use network passphrase=**test1234** to attach to it, then load http://172.25.1.1 in your browser (username/pass=**iblocker/test1234**)

Enjoy!

![](https://www.2transfer.eu/github/pics/firstpage.JPG)


PS: Incoming traffic to iBlocker from all countries IP ranges **is it NOT blocked**; user has to block it, list of countries available at https://github.com/iBlocker-eu/iBlocker/blob/master/bulk-block-countries.txt




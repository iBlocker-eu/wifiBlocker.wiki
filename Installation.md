# * wifiBlocker OPEN (BULLSEYE)

1. Download the **https://www.2transfer.eu/iblocker/iBlocker_OPEN_BULLSEYE.zip**

2. Unzip it and write the .img file on a microSD card (min 4GB, Class 10), using **Win32DiskImager** on Windows or **Etcher** for Linux.

Write img on a new SD card via dd command (format card before): **sudo dd if=wifiBlocker_OPEN_BULLSEYE.img of=/dev/sdb bs=4M status=progress** in case microSD card is detected as **/dev/sdb**, or /dev/mmcblk0

3. Insert card in PI4, power on and in a minute the **wifiBlocker* Wifi (SSID)** would be available; use network passphrase=**test1234** to attach to it.
Load **http://172.25.1.1** in your browser (**username/pass=iblocker/test1234**)
Enjoy!

PS: Incoming traffic to wifiBlocker from all countries IP ranges **is it NOT blocked**; user has to block it, list of countries available at [https://github.com/iBlocker-eu/iBlocker/blob/master/bulk-block-countries.txt](https://github.com/iBlocker-eu/iBlocker/blob/master/bulk-block-countries.txt)


--------------------------//----------------------------


# * wifiBlocker PARANOID (BULLSEYE)
1. Download the https://www.2transfer.eu/iblocker/iBlocker_PARANOID_BULLSEYE.zip

2. Unzip it and write the .img file on a microSD card (min 4GB, Class 10), using  **Win32DiskImager** on Windows or **Etcher** for Linux.

Write img on a new SD card via **dd** command (format card before):
**sudo dd if=wifiBlocker_PARANOID_BULLSEYE.img of=/dev/sdb bs=4M**
in case microSD card is detected as /dev/sdb,  or /dev/mmcblk0

3. Insert card in PI4, power on and in a minute the wifiBlocker_PARANOID Wifi (SSID) would be available; use network passphrase=**test1234** to attach to it.
4. Load http://172.25.1.1 in your browser (username/pass=**iblocker/test1234**)
5. Enjoy!

PS: **Incoming traffic to wifiBlocker from all countries IP ranges is blocked**; outgoing traffic is allowed, so the user has no impact on browsing any website. User should unblock needed countries in case would like to allow access from those countries to his wifiBlocker.

![](https://www.2transfer.eu/github/pics/unblock_country.JPG)


--------------------------//----------------------------

# * Install from script on Pi (UNDER_DEV)
1. Download Raspberry Pi OS (32-bit) Lite (Minimal image based on Debian Buster - [Download](https://www.raspberrypi.org/downloads/raspberry-pi-os/)  )  and flash it to microSD card (**min 4GB, Class 10**), using **Win32DiskImager** on Windows or **Etcher** for Linux.
Or in Linux, write img on a new SD card via dd command (format card before): **sudo dd if=2022-09-06-raspios-bullseye-armhf-lite.img of=/dev/sdb bs=4M** in case microSD card is detected as /dev/sdb, or /dev/mmcblk0
*During OS installation you are asked to create a new user, please create user=iblocker and pass=test1234 (Pass could be changed after finishing the installation)

2. As user iblocker, launch ssh to Pi4, then create folder:   **mkdir /tmp/IB**

3. **sudo wget https://www.2transfer.eu/iblocker/installer_iblocker_BULLSEYE.sh -P /tmp/IB**

4. **sudo chmod 755 /tmp/IB/installer_iblocker_BULLSEYE.sh**

5. **sudo /tmp/IB/installer_iblocker_BULLSEYE.sh**

After installation is finished (Pi4 reboot), **wifiBlocker_ Wifi (SSID)** would be available; use network passphrase=**test1234** to attach to it, then load http://172.25.1.1 in your browser (username/pass=**iblocker/test1234**)

Enjoy!

![](https://www.2transfer.eu/github/pics/firstpage.JPG)


PS: Incoming traffic to wifiBlocker from all countries IP ranges **is it NOT blocked**; user has to block it, list of countries available at https://github.com/iBlocker-eu/iBlocker/blob/master/bulk-block-countries.txt


--------------------------//----------------------------



# * Install on Debian (under DEV)

1. **sudo apt-get install firmware-iwlwifi**  - to install the Wifi driver*. Also below could be needed:

**sudo rfkill unblock all**
                
**sudo rm /dev/rfkill**

and a **reboot**.

2. Create user pi with admin rights and add below line in /etc/sudoers:

**pi ALL=(ALL) NOPASSWD:ALL**

3. As user pi, ssh to Debian then create folder: **mkdir /tmp/IB**

**sudo wget https://www.2transfer.eu/iblocker/installer_DEBIAN.sh -P /tmp/IB**

**sudo chmod 755 /tmp/IB/installer_DEBIAN.sh**

**sudo /tmp/IB/installer_DEBIAN.sh**

After installation is done (PC reboot), wifiBlocker_OPEN Wifi (SSID) would be available; use network passphrase=**test1234** to attach to it, then load **http://172.25.1.1** in your browser (username/pass=**iblocker/test1234**)


*
PS:  **cat /etc/apt/sources.list**

**deb http://security.debian.org/debian-security buster/updates main contrib**

**deb-src http://security.debian.org/debian-security buster/updates main contrib**

**deb http://deb.debian.org/debian/ buster-updates main contrib**

**deb-src http://deb.debian.org/debian/ buster-updates main contrib**

**deb http://ftp.de.debian.org/debian buster main non-free**



And probably a **sudo apt-get update** is needed.


Enjoy!

--------------------------//----------------------------


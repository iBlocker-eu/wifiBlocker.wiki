**iBlocker Installation Steps**

1. Download the image from https://www.2transfer.eu/iblocker/PI4_Paranoid_iBlocker.zip unzip it and flash it to microSD card (**min 4GB, Class 10**), using **Win32DiskImager** on Windows or **Etcher** for Linux.

Write img on a new SD card via dd command (format card before): **sudo dd if=Paranoid.img of=/dev/sdb bs=4M** in case microSD card is detected as /dev/sdb, or /dev/mmcblk0

2. Insert card in PI4, power on and in a minute the **iBlocker_PARANOID Wifi (SSID)** would be available; use network passphrase=**test1234** to attach to it.
3. Load http://172.25.1.1 in your browser (username/pass=**iblocker/test1234**)

Enjoy!

![](https://www.2transfer.eu/github/pics/firstpage.JPG)



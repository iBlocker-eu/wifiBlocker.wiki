**Install iBlocker_PARANOID**
1. Download the https://www.2transfer.eu/iblocker/Paranoid-7Aug2020.tar.gz
2. Unzip it and write the .img file to a microSD card (min 4GB, Class 10), using  **Win32DiskImager** on Windows or **Etcher** for Linux.

Write img on a new SD card via **dd** command (format card before):
**sudo dd if=Paranoid-7Aug2020.img of=/dev/sdb bs=4M**
in case microSD card is detected as /dev/sdb,  or /dev/mmcblk0

3. Insert card in PI4, power on and in a minute the iBlocker_PARANOID Wifi (SSID) would be available; use network passphrase=**test1234** to attach to it.
4. Load http://172.25.1.1 in your browser (username/pass=**iblocker/test1234**)
5. Enjoy!

PS: **Incoming traffic to iBlocker from all countries IP ranges is blocked**; outgoing traffic is allowed. User should unblock needed countries

![](https://www.2transfer.eu/github/pics/unblock_country.JPG)


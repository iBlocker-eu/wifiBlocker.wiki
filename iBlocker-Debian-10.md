iBlocker Installation Steps (tested on Intel NUC)

1. **sudo apt-get install firmware-iwlwifi**  - to install the Wifi driver*
2. Create user pi with admin rights and add below line in /etc/sudoers:

**pi ALL=(ALL) NOPASSWD:ALL**

3. As user pi, ssh to Debian then create folder: **mkdir /tmp/IB**

**sudo wget https://www.2transfer.eu/iblocker/installer_DEBIAN.sh -P /tmp/IB**

**sudo chmod 755 /tmp/IB/installer.sh**

**sudo /tmp/IB/installer.sh**

After installation is done (PC reboot), iBlocker_OPEN Wifi (SSID) would be available; use network passphrase=test1234 to attach to it, then load http://172.25.1.1 in your browser (username/pass=iblocker/test1234)


*
PS:  cat /etc/apt/sources.list
deb http://security.debian.org/debian-security buster/updates main contrib
deb-src http://security.debian.org/debian-security buster/updates main contrib

# buster-updates, previously known as 'volatile'
# A network mirror was not selected during install.  The following entries
# are provided as examples, but you should amend them as appropriate
# for your mirror of choice.
#
 deb http://deb.debian.org/debian/ buster-updates main contrib
 deb-src http://deb.debian.org/debian/ buster-updates main contrib
deb http://ftp.de.debian.org/debian buster main non-free

And probably a **sudo apt-get update** is needed.

Enjoy!
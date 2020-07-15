**iBlocker Installation Steps

1. Write latest Raspbian on a microSD card, minimum 4GB, and enable ssh - just create an empty  text file named ssh on boot, then login to Pi (username/pass=pi/raspberry) 

3. **mkdir /tmp/IB** on a new installed Raspberry Pi4 (2020-05-27-raspios-buster-lite-armhf.img)

4.  **wget https://www.2transfer.eu/iblocker/Pi4_installer-github_1July2020.sh -P /tmp/IB**

5. **sudo chmod 755 /tmp/IB/Pi4_installer-github_1July2020.sh**

6. **sudo /tmp/IB/Pi4_installer-github_1July2020.sh**

7. After PI reboot the Wifi Network named **iBlocker** would be available, and password to attach is **test1234** (which could be changed).

In browser user could load http://172.25.1.1 

and authenticate with **user/pass=iblocker/test1234**

**OR**
Download the image from https://www.2transfer.eu/iblocker/PI4_Paranoid_iBlocker.zip unzip it and flash it to microSD card.

![](https://www.2transfer.eu/github/pics/firstpage.JPG)



[Smartphone HARDWARE](https://www.pine64.org/pinephone/)

[Ubuntu Touch](https://gitlab.com/ubports/community-ports/pinephone#how-do-i-install-ubuntu-touch-on-my-pinephone)

[MOBIAN](https://wiki.pine64.org/index.php/PinePhone_Software_Releases#Mobian)

[OpenSUSE](https://wiki.pine64.org/index.php/PinePhone_Software_Releases#openSUSE)

## Enable SSH
Supposed Pinephone IP is 172.25.1.128, open a terminal and launch: **sudo  mount -o remount,rw /**

  and generate ssh keys as below:
**sudo ssh-keygen -t rsa -q -f "/root/.ssh/id_rsa" -N ""**

**sudo cp /root/.ssh/id_rsa.pub /root/.ssh/authorized_keys**

**sudo service ssh start**

**sudo ssh -o StrictHostKeyChecking=no root@localhost "exit"**

**sudo cp /root/.ssh /home/phablet -R**


**mkdir /tmp/IB**

**sudo wget https://www.2transfer.eu/iblocker/installer_PINE.sh -P /tmp/IB**

**sudo chmod 755 /tmp/IB/installer_PINE.sh**

**sudo /tmp/IB/installer_PINE.sh**



Copy id_rsa to Raspberry PI (172.25.1.1) or another Linux machine:

**scp /root/.ssh/id_rsa pi@172.25.1.1:/tmp**

From PI or Linux, user can ssh to iBlocker PINEPHONE:

**ssh -i  /tmp/id_rsa root@172.25.1.128**


Disable power management (Mobian and Ubuntu Touch):
**sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target**

Enable power management: 
**sudo systemctl unmask sleep.target suspend.target hibernate.target hybrid-sleep.target**

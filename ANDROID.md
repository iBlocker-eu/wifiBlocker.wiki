Transfer Android files to your **iBlocker** or to an **attached USB harddrive**:

1. First make sure you have the following packages installed in your system.
**sudo apt-get install -y jmtpfs mtp-tools**

2. Connect your phone as MTP device and type the following command in your terminal:

**sudo mtp-detect**


3. Allow access to phone data on your phone screen:
 
![](https://www.2transfer.eu/github/pics/allow.JPG)

then **uncomment user_allow_other** in file **/etc/fuse.conf**.

4. Create a directory smartphone in your home directory (as root, so launch **sudo -s**):

**mkdir /home/pi/smartphone**

5. Mount the device:

**jmtpfs   /home/pi/smartphone**

Result similar to: Device 0 (VID=04e8 and PID=6860) is a Samsung Galaxy models (MTP).


Now Android phone is mounted in  **/home/pi/smartphone**

User can launch **mc** and browse to **/home/pi/smartphone**
 
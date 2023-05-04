**SPECS:**
Pi4, Kernel 5.15.84-v8+
LTE Modem SIM7600X 4G HAT (SIM7600E-H), P/N S2-10A32-Z30H2


* 1. Check Qualcomm's driver module file for the wwan0 it is not installed:
lsmod | grep -i wwan

sudo rmod qmi_wwan

* 2. Download Simcom driver and unzip it in new folder /home/iblocker/simcom
wget https://www.waveshare.net/w/upload/0/00/SIM7600_NDIS.7z

* 3. Install Kernel header, and compile the driver (from folder /home/iblocker/simcom ):

sudo apt install raspberrypi-kernel-headers   (UK should be open in Firewall)

sudo make clean

sudo make

sudo insmod /home/iblocker/simcom/simcom_wwan.ko

sudo lsmod | grep -i wwan    - this command should be added in /etc/rc.local before exit 0, or in /etc/modules-load.d/

simcom_wwan            16384  0


**PS1:** NOT OK: Load driver at boot: sudo install /home/iblocker/simcom/simcom_wwan.ko /bin/true

**PS2:** in case Kernell update is needed, follow step from section A.



* 4. Copy sim7600_4G_hat_init in /usr/lib/cgi-bin/modem/AT, and add below line in /etc/rc.local:

sh /usr/lib/cgi-bin/modem/AT/sim7600_4G_hat_init

### sim7600_4G_hat_init is used when Simcom modem is inserted in GPIO of Pi4



* 5. Launch installer_iblocker_BULLSEYE_MODEM.sh 
As user iblocker, ssh to Pi4, then create folder: mkdir /tmp/IB

sudo wget https://www.2transfer.eu/iblocker/installer_iblocker_BULLSEYE_MODEM.sh  -P /tmp/IB

sudo chmod 755 /tmp/IB/installer_iblocker_BULLSEYE_MODEM.sh 

sudo /tmp/IB/installer_iblocker_BULLSEYE_MODEM.sh 

#######################################################################################################
sim7600_4G_hat_init content below:


echo "4" > /sys/class/gpio/export
sleep 0.1
echo "out" > /sys/class/gpio/gpio4/direction
echo "0" > /sys/class/gpio/gpio4/value
echo "6" > /sys/class/gpio/export
sleep 0.1
echo "out" > /sys/class/gpio/gpio6/direction
echo "0" > /sys/class/gpio/gpio6/value


#######################################################################################################

#######################################################################################################
**SECTION A:**
Install a new kernel and then compile the driver 

In case of error when running make, follow below steps: 
sudo apt-get install --reinstall raspberrypi-bootloader raspberrypi-kernel (takes 10-15 min to DL)

Install Dependencies:
sudo apt install git bc bison flex libssl-dev

Install:
sudo apt-get install python2
sudo wget https://raw.githubusercontent.com/RPi-Distro/rpi-source/master/rpi-source -O /usr/local/bin/rpi-source && sudo chmod +x /usr/local/bin/rpi-source && /usr/local/bin/rpi-source -q --tag-update

Run:
rpi-source

From /home/iblocker/simcom run below:
sudo su
make clean
make
ls -ltr 
and below files are generated:
-rw-r--r-- 1 root     root      6896 May  2 20:00 simcom_wwan.o
-rw-r--r-- 1 root     root        37 May  2 20:00 simcom_wwan.mod
-rw-r--r-- 1 root     root        37 May  2 20:00 modules.order
-rw-r--r-- 1 root     root      1349 May  2 20:00 simcom_wwan.mod.c
-rw-r--r-- 1 root     root         0 May  2 20:00 Module.symvers
-rw-r--r-- 1 root     root      4264 May  2 20:00 simcom_wwan.mod.o
-rw-r--r-- 1 root     root     10400 May  2 20:00 simcom_wwan.ko
###########################################################################################################


##################### Compile SIMCOM DRIVER ##############################################################
iblocker@iBlocker:~/simcom $ sudo make clean
rm -rf *.o *~ core .depend .*.cmd *.ko *.mod.c .tmp_versions Module.* modules.order
iblocker@iBlocker:~/simcom $ sudo make
rm -rf *.o *~ core .depend .*.cmd *.ko *.mod.c .tmp_versions Module.* modules.order
make -C /lib/modules/5.15.84-v8+/build M=/home/iblocker/simcom modules
make[1]: Entering directory '/usr/src/linux-headers-5.15.84-v8+'
  CC [M]  /home/iblocker/simcom/simcom_wwan.o
/home/iblocker/simcom/simcom_wwan.c: In function ‘simcom_wwan_suspend’:
/home/iblocker/simcom/simcom_wwan.c:118:17: warning: unused variable ‘dev’ [-Wunused-variable]
  118 |  struct usbnet *dev = usb_get_intfdata(intf);
      |                 ^~~
/home/iblocker/simcom/simcom_wwan.c: In function ‘simcom_wwan_resume’:
/home/iblocker/simcom/simcom_wwan.c:136:1: warning: label ‘err’ defined but not used [-Wunused-label]
  136 | err:
      | ^~~
/home/iblocker/simcom/simcom_wwan.c:131:17: warning: unused variable ‘dev’ [-Wunused-variable]
  131 |  struct usbnet *dev = usb_get_intfdata(intf);
      |                 ^~~
  MODPOST /home/iblocker/simcom/Module.symvers
  CC [M]  /home/iblocker/simcom/simcom_wwan.mod.o
  LD [M]  /home/iblocker/simcom/simcom_wwan.ko
make[1]: Leaving directory '/usr/src/linux-headers-5.15.84-v8+'
iblocker@iBlocker:~/simcom $ sudo make install
rm -rf *.o *~ core .depend .*.cmd *.ko *.mod.c .tmp_versions Module.* modules.order
make -C /lib/modules/5.15.84-v8+/build M=/home/iblocker/simcom modules
make[1]: Entering directory '/usr/src/linux-headers-5.15.84-v8+'
  CC [M]  /home/iblocker/simcom/simcom_wwan.o
/home/iblocker/simcom/simcom_wwan.c: In function ‘simcom_wwan_suspend’:
/home/iblocker/simcom/simcom_wwan.c:118:17: warning: unused variable ‘dev’ [-Wunused-variable]
  118 |  struct usbnet *dev = usb_get_intfdata(intf);
      |                 ^~~
/home/iblocker/simcom/simcom_wwan.c: In function ‘simcom_wwan_resume’:
/home/iblocker/simcom/simcom_wwan.c:136:1: warning: label ‘err’ defined but not used [-Wunused-label]
  136 | err:
      | ^~~
/home/iblocker/simcom/simcom_wwan.c:131:17: warning: unused variable ‘dev’ [-Wunused-variable]
  131 |  struct usbnet *dev = usb_get_intfdata(intf);
      |                 ^~~
  MODPOST /home/iblocker/simcom/Module.symvers
  CC [M]  /home/iblocker/simcom/simcom_wwan.mod.o
  LD [M]  /home/iblocker/simcom/simcom_wwan.ko
make[1]: Leaving directory '/usr/src/linux-headers-5.15.84-v8+'
mkdir -p /lib/modules/`uname -r`/kernel/drivers/net/usb/
cp -f simcom_wwan.ko /lib/modules/`uname -r`/kernel/drivers/net/usb/
depmod


############################################################################################################


root@iBlocker:/home/iblocker/simcom# cat /etc/rc.local
#!/bin/sh -e
#
# rc.local
#
# This script is executed at the end of each multiuser runlevel.
# Make sure that the script will "exit 0" on success or any other
# value on error.
#
# In order to enable or disable this script just change the execution
# bits.
#
# By default this script does nothing.

# Print the IP address
_IP=$(hostname -I) || true
if [ "$_IP" ]; then
  printf "My IP address is %s\n" "$_IP"
fi
sudo insmod /home/iblocker/simcom/simcom_wwan.ko

# Added by hwdsl2 VPN script
(sleep 15
service ipsec restart
service xl2tpd restart
##### echo 1 > /proc/sys/net/ipv4/ip_forward
)&
exit 0

##################################################################################################


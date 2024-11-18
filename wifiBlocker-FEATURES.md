# Enable Encryption Decryption

**CRYPTO HOW TO (commands in bold):**
1. Run in terminal: ```sudo cpan -i Crypt::Twofish```
and follow the instructions.

2. As pi user, launch below below commands in terminal (command to delete .txt files older than 5 minutes from CRYPTO folder, every 12 hours):

```(crontab -l;echo '0 */12 * * * sudo find /var/www/html/CRYPTO/ -name "*.txt" -type f -mmin +5 -exec rm -f {} \; >/dev/null 2>&1')|crontab -```


Command below to empty INSERTED folder every 720 minutes (12 hours)  (files older than 5 min):

```(crontab -l;echo '0 */12 * * * sudo find /usr/lib/cgi-bin/piwall/INSERTED/ -name "*" -type f -mmin +5 -exec rm -f {} \; >/dev/null 2>&1')|crontab -```

                             --------------------//-------------------


Check: ```crontab -l```

Output:
*/2 * * * * sudo find /var/www/html/CRYPTO/ -name "*.txt" -type f -mmin +5 -exec rm -f {} \; >/dev/null 2>&1
0 */12 * * * sudo find /usr/lib/cgi-bin/piwall/INSERTED/ -name "*" -type f -mmin +5 -exec rm -f {} \; >/dev/null 2>&1


```tail -f /var/log/syslog | grep -i cron``` - debug command

Example how to delete all files older than 5 minutes:

```sudo find /tmp -name "*" -type f -mmin +5 -exec rm -f {} \; >/dev/null 2>&1```


------------------------------//--------------------------

Then user could upload the file that needs to be encrypted with a 16 bytes key, download the encrypted file and send it to his partner:

![](https://www.2transfer.eu/github/pics/dlcrypt.JPG)

A .txt extension would be added to the file. The receiver should delete it.


 [HOW TO](https://www.youtube.com/watch?v=osEerk72XCQ)

--------------------------//----------------------------


# Virtual Private Network
**X2LTP VPN SETUP**

From browser access ```http://172.25.1.1```  and select menu ```Config->Configure VPN```:

![](https://www.2transfer.eu/github/pics/vpn1.JPG)


* User should unblock incoming access from his country - Config Menu -> Unblock selected country

Then add your IPSEC_PSK **Pre Shared Key**, **Username**, **Password** and **External_IP** (type in browser "**what is my ip**", or you can use a hostname as my.machine.com).


HELP available at http://wifiblocker.freemyip.com/piwall/HELP/vpn_help.html



[HOW TO](https://www.youtube.com/watch?v=p1bpI7pabxU )

**IKEv2 VPN SETUP**

**1. Add a new IKEv2 connection (as ```sudo -s```, and no spaces between the lines):**

```if ! grep -qs '^include /etc/ipsec\.d/\*\.conf$' /etc/ipsec.conf; then

  echo >> /etc/ipsec.conf

  echo 'include /etc/ipsec.d/*.conf' >> /etc/ipsec.conf

fi```

**Check database with below command (as root: ```sudo -s```):**


```certutil -L -d sql:/etc/ipsec.d```

and delete any certificate using below:

```certutil -D -d sql:/etc/ipsec.d  -n "IKEv2 VPN CA"```


**2. As root (sudo -s) user launch below (replace wifiblocker... with your DNS name, and no spaces between below lines):**

```cat > /etc/ipsec.d/ikev2.conf <<EOF

conn ikev2-cp
  left=%defaultroute
  leftcert=wifiblocker.freemyip.com
  leftid=@wifiblocker.freemyip.com
  leftsendcert=always
  leftsubnet=0.0.0.0/0
  leftrsasigkey=%cert
  right=%any
  rightid=%fromcert
  rightaddresspool=192.168.43.10-192.168.43.250
  rightca=%same
  rightrsasigkey=%cert
  narrowing=yes
  dpddelay=30
  retransmit-timeout=300s
  dpdaction=clear
  auto=add
  ikev2=insist
  rekey=no
  pfs=no
  ike=aes256-sha2,aes128-sha2,aes256-sha1,aes128-sha1
  #ikev2=insist
  phase2alg=aes_gcm-null,aes128-sha1,aes256-sha1,aes128-sha2,aes256-sha2
  ikelifetime=24h
  salifetime=24h
EOF
```
**3. For Libreswan 3.23 and newer launch below as root (sudo -s), no spaces between below lines:**

```cat >> /etc/ipsec.d/ikev2.conf <<EOF

  modecfgdns="8.8.8.8 8.8.4.4"

  encapsulation=yes

  mobike=no

EOF
```
**4. Generate Certificate Authority (CA) and VPN server certificates (no space between below lines):**

```certutil -z <(head -c 1024 /dev/urandom) \
  -S -x -n "IKEv2 VPN CA" \
  -s "O=IKEv2 VPN,CN=IKEv2 VPN CA" \
  -k rsa -g 3072 -v 120 \
  -d sql:/etc/ipsec.d -t "CT,," -2
```


**Response:**

Generating key.  This may take a few moments...
```
Is this a CA certificate [y/N]? y
Enter the path length constraint, **enter** to skip [<0 for unlimited path]: > 
Is this a critical extension [y/N]? N
```

**5.  Generate VPN server certificate (replace wifiblocker... with your DNS name, and no spaces between below lines):**
```
certutil -z <(head -c 1024 /dev/urandom) \
  -S -c "IKEv2 VPN CA" -n "wifiblocker.freemyip.com" \
  -s "O=IKEv2 VPN,CN=wifiblocker.freemyip.com" \
  -k rsa -g 3072 -v 120 \
  -d sql:/etc/ipsec.d -t ",," \
  --keyUsage digitalSignature,keyEncipherment \
  --extKeyUsage serverAuth \
  --extSAN "dns:wifiblocker.freemyip.com"
```
**6. Generate client certificate(s), then export the .p12 file that contains the client certificate, private key, and CA certificate:**

**Note**: You may repeat this step to generate certificates for additional VPN clients, but make sure to replace every vpnclient with vpnclient2, etc. To connect multiple IKEv2 clients from behind the same NAT (e.g. home router) at the same time, you will need to generate a unique certificate for each client. 

**Generate client certificate for “vpnclient” (no spaces between below lines):** 
```
certutil -z <(head -c 1024 /dev/urandom) \
  -S -c "IKEv2 VPN CA" -n "vpnclient" \
  -s "O=IKEv2 VPN,CN=vpnclient" \
  -k rsa -g 3072 -v 120 \
  -d sql:/etc/ipsec.d -t ",," \
  --keyUsage digitalSignature,keyEncipherment \
  --extKeyUsage serverAuth,clientAuth -8 "vpnclient"
```
**7. Export .p12 file (generated in the folder from where you launch the command):**
```
pk12util -d sql:/etc/ipsec.d -n "vpnclient" -o vpnclient.p12
```
Response:
```
Enter password for PKCS12 file:
Re-enter password: test#1234
pk12util: PKCS12 EXPORT SUCCESSFUL
```
**Response: vpnclient.p12 is created in your folder.**


**8.  (For iOS clients) Export the CA certificate as ca.cer:**
```
certutil -L -d sql:/etc/ipsec.d -n "IKEv2 VPN CA" -a -o ca.cer
```
**9. To check database launch below**
```
certutil -L -d sql:/etc/ipsec.d
```
**Response:**

```Certificate Nickname                                         Trust Attributes
                                                             SSL,S/MIME,JAR/XPI
IKEv2 VPN CA                                                 CTu,u,u
wifiblocker.freemyip.com                                     u,u,u
vpnclient                                                    u,u,u
```
**10. (Important) Restart the IPsec service:**
```
service ipsec restart
```
**Note:** please make sure that every line from ```/etc/ipsec.d/ikev2.conf```  below line "conn ikev2-cp", starts with 2 spaces.

**11. Configure IKEv2 VPN clients:**
```
https://github.com/hwdsl2/setup-ipsec-vpn/blob/master/docs/ikev2-howto.md#configure-ikev2-vpn-clients
```
WINDOWS CLIENT:
```
https://github.com/hwdsl2/setup-ipsec-vpn/blob/master/docs/ikev2-howto.md#android
```

**VPN CHECKS**

```sudo ipsec verify```

Verifying installed system and configuration files

```
Version check and ipsec on-path                         [OK]
Libreswan 4.12
Checking for IPsec support in kernel                    [OK]
 NETKEY: Testing XFRM related proc values
         ICMP default/send_redirects                    [OK]
         ICMP default/accept_redirects                  [OK]
         XFRM larval drop                               [OK]

Pluto ipsec.conf syntax                                 [OK]

Checking rp_filter                                      [OK]

Checking that pluto is running                          [OK]

 Pluto listening for IKE on udp 500                     [OK]

 Pluto listening for IKE/NAT-T on udp 4500              [OK]

 Pluto ipsec.secret syntax                              [OK]

Checking 'ip' command                                   [OK]

Checking 'iptables' command                             [OK]

Checking 'prelink' command does not interfere with FIPS [OK]

Checking for obsolete ipsec.conf options                [OBSOLETE KEYWORD]

Warning: ignored obsolete keyword 'interfaces'
```

```sudo ipsec status```




--------------------------//----------------------------

# TIMETABLE
User can block Internet access for **wlan0**, which means that all devices attached via Wifi to **wifiBlocker Access Point**,  won't have access to Internet for specified time-interval:

**Declare a time-interval:**

![](https://www.2transfer.eu/github/pics/timetable_SAVE.JPG)


**Check the time-interval:**

![](https://www.2transfer.eu/github/pics/timetable_CHECK.JPG)


**Reset the time-interval:**

![](https://www.2transfer.eu/github/pics/timetable-RESET.JPG)


 [HOW TO](https://www.youtube.com/watch?v=o5SXhhF33xo)

--------------------------//----------------------------


# CHECK ACCESS

User can check the websites accessed by the devices attached to Internet via the **wifiBlocker Access Point**:


User should go to **Block ADS Menu** and press "**Check Access**" button, then insert the device **IPv4** or **IPv6** address:

**IPv4:**

![](https://www.2transfer.eu/github/pics/access_IPv4.JPG)


**IPv6:**

![](https://www.2transfer.eu/github/pics/access_IPv6.JPG)

The user can create a **txt file** with those accessed websites and **block them via Block ADS Menu**:

![](https://www.2transfer.eu/github/pics/block_ADS.JPG)

--------------------------//----------------------------


# Block COUNTRIES
User can block access from countries IP(v4/v6) ranges (can select country or upload a text list):

![](https://www.2transfer.eu/github/pics/block_countries.JPG)

List of countries IDs available at [https://github.com/iBlocker-eu/iBlocker/blob/master/bulk-block-countries.txt](https://github.com/iBlocker-eu/iBlocker/blob/master/bulk-block-countries.txt  - just delete the country you are located in, before uploading the list)

An ipset list is created as below:

```ipset list```

45.87.1X0.0/22
31.14.3Z.0/23
45.80.1A6.0/22
45.67.1B6.0/22
37.251.C92.0/21
45.80.D.0/22

and external access **from** those IP ranges would be blocked.

--------------------------//----------------------------

# Backup Smartphone (Android)

Transfer Android files to your **wifiBlocker** or to an **attached USB harddrive**:

1. First make sure you have the following packages installed in your system:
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
 

**USB Camera**

iBlocker is configured for an USB camera: a daemon will automatically detect it and use it via motion.
motion.conf settings below:


daemon on

setup_mode off

; pid_file value

; log_file value

log_level 6

; target_dir value

target_dir /opt/IB/MOTION

videodevice /dev/video0

ideo device.  See motion_guide.html

; vid_control_params value

work camera stream.

; netcam_url value

g. vc.ril.camera for pi camera).

; mmalcam_name value

rs (see raspivid/raspistill tool documentation)

; mmalcam_control_params value

width 1920

height 1080

framerate 24

text_left CAMERA1

text_right %Y-%m-%d\n%T-%q

emulate_motion off

threshold 5000

; noise_level 32

despeckle_filter EedDl

minimum_motion_frames 1

event_gap 60

pre_capture 3

post_capture 5

; on_event_start value

; on_event_end value

; on_movie_end value

picture_output off

picture_filename %Y%m%d%H%M%S-%q

movie_output on

movie_max_time 60

movie_quality 100

movie_codec mpeg4

movie_filename %t-%v-%Y%m%d%H%M%S

webcontrol_port 8080

webcontrol_localhost off

webcontrol_parms 0

stream_port 8081

stream_localhost off

stream_quality 40

stream_maxrate 20

; camera /usr/etc/motion/camera1.conf

; camera /usr/etc/motion/camera2.conf

; camera /usr/etc/motion/camera3.conf

; camera /usr/etc/motion/camera4.conf

; camera_dir /usr/etc/motion/conf.d

movie_passthrough on



**wifiBlocker could have AP in 2.4 Ghz or 5 Ghz. /etc/hostapd/hostapd.conf for each freq are below (between ---//---):**

**/etc/hostapd/hostapd.conf for 2.4 GHz:**

--------------------------//--------------------------

interface=wlan0

driver=nl80211

ssid=wifiBlocker_PARANOID_BLACK

**hw_mode=g**

**channel=6**

ieee80211n=1

wmm_enabled=1

ht_capab=[HT40][SHORT-GI-20][DSSS_CCK-40]

macaddr_acl=0

auth_algs=1

wpa=2

wpa_key_mgmt=WPA-PSK

wpa_passphrase=test1234

rsn_pairwise=CCMP

--------------------------//--------------------------






**/etc/hostapd/hostapd.conf for 5 GHz:**

--------------------------//--------------------------


interface=wlan0

driver=nl80211

ssid=wifiBlocker_PARANOID_BLACK

**hw_mode=a**

**channel=36**

ieee80211n=1

wmm_enabled=1

ht_capab=[HT40][SHORT-GI-20][DSSS_CCK-40]

macaddr_acl=0

auth_algs=1

wpa=2

wpa_key_mgmt=WPA-PSK

wpa_passphrase=test1234

rsn_pairwise=CCMP

--------------------------//--------------------------

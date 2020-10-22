**iBlocker could have AP in 2.4 Ghz or 5 Ghz. /etc/hostapd/hostapd.conf for each freq are below:**

**/etc/hostapd/hostapd.conf for 2.4 GHz:**
##Comment This is the name of the WiFi interface we configured above
interface=wlan0
# Use the nl80211 driver with the brcmfmac driver
driver=nl80211
# This is the name of the network
ssid=iBlocker_PARANOID_BLACK
# Use the 2.4GHz band; **iw list display all channels**
**hw_mode=g**
# Use channel 6
**channel=6**
# Enable 802.11n
ieee80211n=1
# Enable WMM
wmm_enabled=1
# Enable 40MHz channels with 20ns guard interval
ht_capab=[HT40][SHORT-GI-20][DSSS_CCK-40]
# Accept all MAC addresses
macaddr_acl=0
# Use WPA authentication
auth_algs=1
# Require clients to know the network name ignore_broadcast_ssdi=0
# Use WPA2
wpa=2
# Use a pre-shared key
wpa_key_mgmt=WPA-PSK
# The network passphrase
wpa_passphrase=test1234
# Use AES, instead of TKIP
rsn_pairwise=CCMP



**/etc/hostapd/hostapd.conf for 5 GHz:**
# This is the name of the WiFi interface we configured above
interface=wlan0
# Use the nl80211 driver with the brcmfmac driver
driver=nl80211
# This is the name of the network
ssid=iBlocker_PARANOID_BLACK
# Use the 5 GHz band: hw_mode=a,channel=36; and 2.4 Ghz: hw_mode=g, channel = 6; **iw list display all channels**
**hw_mode=a**
# Use channel 36
**channel=36**
# Enable 802.11n
ieee80211n=1
# Enable WMM
wmm_enabled=1
# Enable 40MHz channels with 20ns guard interval
ht_capab=[HT40][SHORT-GI-20][DSSS_CCK-40]
# Accept all MAC addresses
macaddr_acl=0
# Use WPA authentication
auth_algs=1
# Require clients to know the network name ignore_broadcast_ssdi=0
# Use WPA2
wpa=2
# Use a pre-shared key
wpa_key_mgmt=WPA-PSK
# The network passphrase
wpa_passphrase=test1234
# Use AES, instead of TKIP
rsn_pairwise=CCMP

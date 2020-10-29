1. Login to your Iblocker and cd /var/www/html/piwall 
2. sudo wget https://www.2transfer.eu/iblocker/update/home/BACKUP/5Sep_9_28_35/piwall_html/blockads.html -P /var/www/html/piwall
3. sudo chmod 644 /var/www/html/piwall/blockads.html


5. cd /usr/lib/cgi-bin/piwall/
6. sudo wget https://www.2transfer.eu/iblocker/update/home/BACKUP/5Sep_9_28_35/piwall_cgi/check_access.cgi -P /usr/lib/cgi-bin/piwall/
7. sudo chmod 755 /usr/lib/cgi-bin/piwall/check_access.cgi
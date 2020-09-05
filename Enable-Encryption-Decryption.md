**CRYPTO HOW TO (commands in bold):**
1. Run in terminal: **sudo cpan -i Crypt::Twofish**
and follow the instructions.

2. As pi user, launch below below commands in terminal (command to delete .txt files older than 5 minutes from CRYPTO folder, every 12 hours):

**(crontab -l;echo '0 */12 * * * sudo find /var/www/html/CRYPTO/ -name "*.txt" -type f -mmin +5 -exec rm -f {} \; >/dev/null 2>&1')|crontab -**


Command below to empty INSERTED folder every 720 minutes (12 hours)  (files older than 5 min):

**(crontab -l;echo '0 */12 * * * sudo find /usr/lib/cgi-bin/piwall/INSERTED/ -name "*" -type f -mmin +5 -exec rm -f {} \; >/dev/null 2>&1')|crontab -**

                                   --------------------------------------//--------------------------------------


Check: **crontab -l**

Output:
*/2 * * * * sudo find /var/www/html/CRYPTO/ -name "*.txt" -type f -mmin +5 -exec rm -f {} \; >/dev/null 2>&1
0 */12 * * * sudo find /usr/lib/cgi-bin/piwall/INSERTED/ -name "*" -type f -mmin +5 -exec rm -f {} \; >/dev/null 2>&1


**tail -f /var/log/syslog | grep -i cron** - debug command

Example how to delete all files older than 5 minutes:

**sudo find /tmp -name "*" -type f -mmin +5 -exec rm -f {} \; >/dev/null 2>&1**

------------------------------//--------------------------

Then user could upload the file that needs to be encrypted with a 16 bytes key, download the encrypted file and send it to his partner:

![](https://www.2transfer.eu/github/pics/dlcrypt.JPG)

A .txt extension would be added to the file. The receiver should delete it.


 [HOW TO](https://www.youtube.com/watch?v=osEerk72XCQ)
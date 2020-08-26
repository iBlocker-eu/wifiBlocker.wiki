mount -o remount,rw /

Supposed Pinephone IP is 172.25.1.128, open a terminal and generate ssh keys as root:
sudo ssh-keygen -t rsa -q -f "/root/.ssh/id_rsa" -N ""
sudo cp /root/.ssh/id_rsa.pub /root/.ssh/authorized_keys
sudo ssh -o StrictHostKeyChecking=no root@localhost "exit"

sudo cp /root/.ssh /home/phablet -R
sudo service ssh start

SCP id_rsa to Raspberry PI (172.25.1.1):
scp /root/.ssh/id_rsa pi@172.25.1.1:/tmp

From PI:
ssh -i  /tmp/id_rsa root@172.25.1.128     - must be logged in to PinePhone , doar ca root merge ssh ul pa Pinephone


ADD REPOSITORY:

sudo add-apt-repository ppa:phablet-team/tools

sudo apt-get update

apt-get install apache2



apt-get update --fix-missing
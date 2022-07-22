# **Backup microSD card on a Linux:**

Supposed the microSD is detected as /dev/sdc: **sudo dd bs=4M if=/dev/sdc of=iBlocker_OPEN_BULLSEYE.img**

Supposed the microSD is detected as /dev/mmcblk0:  **sudo dd bs=4M if=/dev/mmcblk0 of=iBlocker_OPEN_BULLSEYE.img**

---------------------//--------------------


# **Write .img file to a formatted microSD card, under Linux:**

Supposed the microSD is detected as /dev/sdc: **sudo dd if=iBlocker_OPEN_BULLSEYE.img of=/dev/sdc bs=4M**

Supposed the microSD is detected as /dev/mmcblk0:  **sudo dd if=iBlocker_OPEN_BULLSEYE.img of=/dev/mmcblk0 bs=4M**

---------------------//--------------------
# **Create a .zip archive in Linux (from file):**
 **zip iBlocker_Paranoid_BULLSEYE.zip iBlocker_PARANOID_BULLSEYE.img**

---------------------//--------------------



# **Change iBlocker system date and time:**

**sudo date -s "Wed Nov 29 20:29:32 GMT 2018"**

---------------------//--------------------

# Mount an .img file

Check .img command: **fdisk -l iBlocker_OPEN.img**

**fdisk -l iBlocker_OPEN.img**

....

Device                     Boot       Start       End      Sectors    Size    Id     Type

iBlocker_OPEN.img1        8192  532479  524288  256M  c W95 FAT32 (LBA)

iBlocker_OPEN.img2      **532480** 7804927 7272448  3.5G 83 Linux



Calculation: **532480 x 512 = 272629760**

Mount command: **mount -o loop,rw,sync,offset=272629760 iBlocker_OPEN.img /tmp/media/ -t auto**

---------------------//--------------------
# Decompress .xz archive
gzip -d 2022-04-04-raspios-bullseye-armhf-lite.img.xz

xz --decompress 2022-04-04-raspios-bullseye-armhf-lite.img.xz

---------------------//--------------------

# Archive a folder

To create a .tar.gz from folder: **tar -czvf IBlocker.tar.gz /tmp/folder**

---------------------//--------------------

# Untar a .tar.gz file

Decompress a .tar.gz archive: **tar -xvzf IBlocker.tar.gz**


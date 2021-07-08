**Backup microSD card on a Linux:**

Supposed the microSD is detected as /dev/sdc: **sudo dd bs=4M if=/dev/sdc of=iBlocker_OPEN.img**

Supposed the microSD is detected as /dev/mmcblk0:  **sudo dd bs=4M if=/dev/mmcblk0 of=iBlocker_OPEN.img**


**Write .img file to a formatted microSD card, under Linux: **

Supposed the microSD is detected as /dev/sdc: **sudo dd if=IBlocker.img of=/dev/sdc bs=4M**

Supposed the microSD is detected as /dev/mmcblk0:  **sudo dd if=IBlocker.img of=/dev/mmcblk0 bs=4M**




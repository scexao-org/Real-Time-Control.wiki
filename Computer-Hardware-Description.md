# Overview

Computer scexaoPROC is the main real-time computer for SCExAO operation.


OS installed on two SSDs (INTEL SSD DC S4600 SSDSC2KG - 960 GB)
USB key with recent Ubuntu ISO image is plugged in, so that it can be remotely installed.
Use Setup/BIOS boot order to select boot option

Note: when installing new OS on one of the two drives, it is safer to disable the other drive in order to avoid accidentally writing on ot.

To enable/disable, go to :
Setup/BIOS -> Platform Conf -> PCH Configuration -> PCH sSATA Configuration
Press “SPACE” to enable/disable Port4 or Port5

Boot drive: /dev/sdf2 (Intel SSD Port4 in BIOS)

4.19.15-rt12

4.18.0-25-lowlatency
This is the boot currently used for SCExAO operation

Boot drive /dev/sdg2 (Intel SSD Port5 in BIOS)
Ubuntu 18.10
4.18.0.-14-generic

Note: Type “ESC” during boot to access grub


# Hardware summary

- Intel Xeon Gold 6140 Processor (x2)


# Storage

OS on 960GB SSD intel

Write speed, measured by command

    dd if=/dev/zero of=/home/scexao/test1.img bs=10G count=1 oflag=dsync


Disk   |  Purpose   |mount point    | Write speed
-------|-------------|------|----------------
Intel SSD | main |root  | 181 MB/s
22TB RAID0 | Temporary Data (for one night) | /mnt/md0 |644 MB/s
120TB RAID6 | Data storage (multiple nights) | /mnt/sdata00 | 668 MB/s


Data storage (multiple nights) on RAID6:
https://www.raidmachine.com/Manuals/RAID-Machine-JBOD-5000.pdf

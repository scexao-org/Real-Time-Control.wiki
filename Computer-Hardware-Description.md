# Overview

Computer scexaoPROC is the main real-time computer for SCExAO operation.  

It's a TYAN server containing number of GPUs, networking interfaces, and an extension PCIe rack.  
There are two RAID arrays - `md0` inside the main computer rack, a 22TB RAID0 for single-night recordings, and `sdata00`, a 120 TB RAID6 long-term storage in an expansion rack.


- OSes installed on two SSDs (INTEL SSD DC S4600 SSDSC2KG - 960 GB). These SSDs are physically **identical** and are in physical slots 0 and 1 in the server. They're identified as port 4 and 5 in the BIOS.
- USB key with recent Ubuntu ISO image is plugged in, so that it can be remotely installed using IPMI supported KVM. Remote KVM allows to access BIOS and select boot option for installs.

Note: when installing new OS on one of the two drives, it is safer to disable the other drive (or yet better, to **physically unplug it**) in order to avoid accidentally writing on it.


**The Ubuntu installer does NOT let you easily identify which Intel SSD is which. Do NOT trust the sda, sdb, sdc, ... enumeration order.**

To enable/disable, go to :
Setup/BIOS (Esc/F2) -> Platform Configuration -> PCH Configuration -> PCH sSATA Configuration
Press “SPACE” to enable/disable Port4 or Port5

#### As of May 2020

Current operations on **SSD Port 4**
Ubuntu 19.10 - various kernels installed - we use 4.18.0-25-lowlatency

New install in progress on **SSD Port 5**
Ubuntu 20.04 - Linux 5.6.10 real-time

**Note:** the new GRUB (Ubuntu 20.04, Port 5) lists OSes on both disks. Therefore booting on SSD P5 allows to switch to either OS within GRUB, without needing to change the boot order in BIOS.


# Hardware summary

- Intel Xeon Gold 6140 Processor 18 cores (x2)
- 315 GB RAM
- 2 embedded 1 GbE NIC + 1 GbE IPMI

#### PCIe: main rack
- 2x10 GbE NIC
- ConnectX-4 - 2x100 GbE NIC
- ConnectX-5 - 2xEDR/100 GbE NIC
- Cubix Xpander chassis interface
- GTX 1080 Ti (x2)
- GTX 2080 Ti (x2)
- BMC DM interface

#### PCIe: Cubix Xpander chassis
- Extern SAS dual port interface (to JBOD)
- GTX 980 Ti (x4)


# Storage

#### Main rack
- OS: Intel SSD 960 GB (x2)
- One night RAID0: Seagate Exos 7E2000 2TB (x12)

#### JBOD expansion rack
- ST12000 12 TB drives (x19, 12 used)

Write speed, measured by command

    fio --name TEST --eta-newline=5s --filename=fio-tempfile.dat --rw=write --size=500m --io_size=10g --blocksize=1024k --ioengine=libaio --fsync=10000 --iodepth=32 --direct=1 --numjobs=5 --runtime=60 --group_reporting



Disk   |  Purpose   |mount point    | Write speed
-------|-------------|------|----------------
Intel SSD | main |root  | 488 MB/s
22TB RAID0 | Temporary Data (for one night) | /mnt/md0 | 1189 MB/s
120TB RAID6 | Data storage (multiple nights) | /mnt/sdata00 | 1567 MB/s


Data storage (multiple nights) on RAID6:
https://www.raidmachine.com/Manuals/RAID-Machine-JBOD-5000.pdf

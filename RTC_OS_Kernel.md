## General info for the OS / Kernel / Drivers / main libraries on the RTC

This page as of May 2020, while upgrading the RTC stack.
This is an overview of the specifics of the system.

This page is not meant as a tutorial, but as a cheatsheet as you go along the rest of the install guideline pages. Several of those steps will be scripted.

### Partitionning

3 partitions + swap over Intel 960 GB SSD:
```
/boot/efi   512M fat32
/           300G btrfs
/home       570G btrfs
SWAP        23.75G
```


### Versions

- OS: Ubuntu Server 20.04 LTS
(for the install; LXDE will get installed in time)

- Kernel:
OS ships with stock 5.4.0-generic
We deploy (post-install) the real time kernel **5.6.10-rt5**, which is hand compiled from the stock kernel 5.6.10 and the RT patch 5.6.10-rt5.
See below for a recap of the customizations applied to the kernel.


- NVIDIA drivers 440

- CUDA toolkit 10.2

- MAGMA 2.5.3

- Python 3.7 shipped with Anaconda3

### Network

The minimum you want to set on OS install (the rest after):

- `enp1s0f0` DHCP
- `enp1s0f1` the usual static IP

### Convenience

- Copy the SSH keys over from the previous OS, this avoids ssh network hassle. **DO NOT** upload them, back them on a drive, email them. This is not automated and that's on purpose.
If the keys are lost - we'll just need to re-set all computers to ssh password-less with the new keys.

- Also back the `fstab` somewhere, it'll save time to end up with the configuration for the mountpoints below.

### Mountpoints

Besides the ones given in the **Partitioning** above:

```
/milk/shm	tmpfs	# For SHM
/mnt/md0			# The RAID0
/mnt/sdata00		# The bigger RAID6
/mnt/oldRTC			# The previous OS
# If the previous OS was partitioned as listed here:
/mnt/oldRTCroot		# The previous OS, partition /
/mnt/oldRTChome		# The previous OS, partition /home
```

### Kernel compilation options recap

- General setup
	- Timers subsystem
		- Timer tick handling
			- **Full dynticks system**
		- Preemption model
			- **Fully preemptible kernel**
		- CPU/Task time and stats accounting
			- **Fine granularity ... IRQ time accounting**
- Processor type and features
	- Timer frequency
		- **1 kHz**
		
### GRUB recap

The ultimate GRUB command line (**TBC** if we will actually use isolcpus):
```
GRUB_CMDLINE_LINUX_DEFAULT="intel_pstate=disable no_stf_barrier mds=off mitigations=off nosoftlockup intel_idle.max_cstate=0 processor.max_cstate=0 mce=ignore_ce idle=poll nmi_watchdog=0"
```
If we decide to go for hard CPU shielding, add to that:
```
"isolcpus=16-35 nohz=on nohz_full=16-35 rcu_nocbs=16-35 skewtick=on"
```



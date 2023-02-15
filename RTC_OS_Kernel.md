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

2023-01 - for info, current sc5 and sc6 GRUB lines:

scexao6: 
```
newopts no_stf_barrier nomodeset mds=off processor.max_cstate=2 mitigations=off nosoftlockup mce=ignore_ce idle=poll nmi_watchdog=0 isolcpus=nohz,domain,managed_irq,6-15,22-31,100-110 nohz=on rcu_nocbs=6-15,22-31,100-110 pcie_aspm=off amd_iommu=off iommu=soft pci=realloc=off,pcie_scan_all,big_root_window pcie_port_pm=off skew_tick=1 rcutree.kthread_prio=95 swiotlb=8192
```

scexao5:
```
no_stf_barrier mds=off mitigations=off nosoftlockup mce=ignore_ce idle=poll nmi_watchdog=0 isolcpus=nohz,domain,managed_irq,6-17,22-35 nohz=on nohz_full=6-17,22-35 rcu_nocbs=6-17,22-35 rcu_nocb_poll skew_tick=1 iommu=force intel_iommu=on pcie_aspm=off swiotlb=8192 pci=realloc=off,routeirq,pcie_scan_all,big_root_window pcie_port_pm=off rcutree.kthread_prio=95 kmemleak=off
```

Quick summary of those options (look up the official kernel doc):

- `no_stf_barrier mds=off mitigations=off`: disable protection against some attacks [here](https://linuxreviews.org/HOWTO_make_Linux_run_blazing_fast_(again)_on_Intel_CPUs).
- `nosoftlockup nmi_watchdog=0`: disable lockup/deadlock detectors.
- `isolcpus=nohz,domain,managed_irq,6-17,22-35 nohz=on nohz_full=6-17,22-35 rcu_nocbs=6-17,22-35 rcu_nocb_poll skew_tick=1`: there's probably some redundancy there. Disable scheduler and timer ticks on chosen CPUs, and keep them as far away from any and all kernel housekeeping tasks.
- `iommu=force intel_iommu=on pcie_aspm=off swiotlb=8192 pci=realloc=off,routeirq,pcie_scan_all,big_root_window pcie_port_pm=off`: related to IOMMU and PCI devices. Useful if 1/ lots of PCI devices and 2/ fast low latency requirements for PCI devices.
	- `iommu=force intel_iommu=on` or `amd_iommu`: whether the kernel or a hardware chipset or something else is used for memmapping between PCI devices and RAM. Can completely bust DMA on some peripherals if its not configured right.
	- `swiotlb=8192` allocate more software IO slabs than the default. Important if many PCI devices.
	- `pci=realloc=off,routeirq,pcie_scan_all,big_root_window pcie_port_pm=off`: PCI power management disable and give a lot of room for PCI adressing.
- `rcutree.kthread_prio=95`: give default permission of 95 to RCU threads. Convenient to avoid RCU stalls. This is for the `rcuc` threads that run one per CPU even on isolated cores. Yes that's higher than the userland RT workload, but if the `rcuc` thread doesn't get running cycles, the system is eventually gonna crash from a RCU deadlock.
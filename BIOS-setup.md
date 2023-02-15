# BIOS setup 

### Disable Hyperthreading

Socket Configuration | Processor Configuration | Hyperthreading [ALL]: Disable


### Set CPU and UPI to max speed

Socket Configuration | UPI Configuration | UPI General Configuration | Link Frequency Select:  [10.4GB/s]

Socket Configuration | Memory Frequency :  Auto->2666


### C-states and P-states

Note: On recent processor, C-state and P-state control can be disabled by the kernel boot line.
They probably can't be reenabled if disabled in BIOS.

To access CPU freq above default 2.3 GHz, Pstates, Turbo and CPU flex Ratio should be enabled. Under Socket Configuration | Advanced Power Management Configuration | CPU P state Control :

- SpeedStep (Pstates) -> Enable
-  Boost perf mode -> Max perf
- Energy efficient turbo -> Disabled
- Turbo mode -> Enabled
- CPU flex Ratio Override -> Enabled
- CPU core Flex Ratio -> 37

Under Socket Configuration / Advanced Power Management Configuration / CPU C state Control :

-  CPU C6 report -> Disable
- Enhanced Halt State (C1E)  ->  Disable
 - Package C State -> C0/C1 state


## Once a Linux actually runs:

To take advantage of these settings, remember to run :
	
    # Mainstream kernels w/ cpupower
    sudo cpupower frequency-set --governor performance
    # RT kernels
    echo performance | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor


Check max processor frequency:

    lscpu -a -e

Check current frequency:

    grep MHz /proc/cpuinfo

Links:
https://www.thomas-krenn.com/en/wiki/Processor_P-states_and_C-states
https://vstinner.github.io/intel-cpus.html






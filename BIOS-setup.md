
## Disable Hyperthreading

Socket Configuration | Processor Configuration | Hyperthreading [ALL]: Disable


## Set CPU and UPI to max speed

Socket Configuration | UPI Configuration | UPI General Configuration | Link Frequency Select:  [10.4GB/s]

Socket Configuration | Memory Frequency :  Auto->2666


## C-states and P-states

See: https://www.thomas-krenn.com/en/wiki/Processor_P-states_and_C-states

To access CPU freq above default 2.3 GHz, Pstates, Turbo and CPU flex Ratio should be enabled. Under Socket Configuration | Advanced Power Management Configuration | CPU P state Control :

- SpeedStep (Pstates) -> Enable
-  Boost perf mode -> Max perf
- Energy efficient turbo -> Disabled
- Turbo mode -> Enabled
- CPU flex Ratio Override -> Enabled
- CPU core Flex Ratio -> 37

To take advantage of these settings, remember to run :

    sudo cpupower frequency-set --governor performance


Under Socket Configuration / Advanced Power Management Configuration / CPU C state Control :

-  CPU C6 report -> Disable
- Enhanced Halt State (C1E)  ->  Disable
 - Package C State -> C0/C1 state


Check max frequ:

    lscpu -a -e

Check current frequ:

    grep MHz /proc/cpuinfo

Links:
https://vstinner.github.io/intel-cpus.html






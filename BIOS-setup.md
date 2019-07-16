
## Disable Hyperthreading

Socket Configuration / Processor Configuration / Hyperthreading [ALL]: Disable


## Set CPU and UPI to max speed

Socket Configuration / UPI Configuration / UPI General Configuration / Link Frequency Select:  [10.4GB/s]

Socket Configuration / Memory Frequency : Auto -> 2666


## C-states and P-states

See: https://www.thomas-krenn.com/en/wiki/Processor_P-states_and_C-states

Socket Configuration / Advanced Power Management Configuration / CPU P state Control / SpeedStep (Pstates) : Enable -> Disabled

Socket Configuration / Advanced Power Management Configuration / CPU P state Control / Energy Efficient Turbo : Enable -> Disabled

Socket Configuration / Advanced Power Management Configuration / CPU C state Control / CPU C6 report : Auto ->  Disable

Socket Configuration / Advanced Power Management Configuration / CPU C state Control / Enhanced Halt State (C1E) : Enabled ->  Disable
 
Socket Configuration / Advanced Power Management Configuration / Package C state Control / Package C State: Auto -> C0/C1 state



## Others

SpeedStep (Pstates) -> Enabled
Boost perf mode -> Max perf
Energy efficient turbo -> Enabled
Turbo mode -> Enabled
CPU flex Ratio Override -> Enabled
CPU core Flex Ratio -> 37

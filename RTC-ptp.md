Setting Precision Time Protocol (ptp)

---

# Overview

- scexaoRTC ptpd2 version 2.3.1: master
- scexao2, ptpd2 version 2.3.1: slave
- ao188rtc ptpd2 version 2.3.1: slave
- MEC: slave
- scexao1: slave

Upcoming changes: use ptp on a common network, either subaru or upcoming SCExAO LAN


Output log on slave side, see [ptpd2 man page](https://www.systutorials.com/docs/linux/man/8-ptpd2/) for output log fields.
 
    # Timestamp, State, Clock ID, One Way Delay, Offset From Master, Slave to Master, Master to Slave, Observed Drift, Last packet Received, One Way Delay Mean, One Way Delay Std Dev, Offset From Master Mean, Offset From Master Std Dev, Observed Drift Mean, Observed Drift Std Dev, raw delayMS, raw delaySM

## scexaoCTRL - scexaoRTC

On scexaoRTC

    sudo ptpd -CEMU -u 10.20.20.1 -i ens5f0 # --> to sc1
    sudo ptpd -CEMLnU -u 10.20.70.2 -i ens8f1 & # --> to sc1
    sudo ptpd -CEMLnU -u 10.20.60.52 -i ens2f0 & # --> to MEC

`C`: foreground
`E`: peer-to-peer
`M`: Master only
`U`: Unicast packets only
`L`: Ignore lock (multiple master processes)
`n`: Do not alter clock



on scexao2

    sudo ptpd -sECVU -u 10.20.20.2 -i eth5 &

On scexao1

    sudo ptpd -sECVU -u 10.20.70.1 -i enp4s0f0 &

On MEC

    sudo ptp4l -i eth2 -s # Not found how to make it work
    sudo ptpd2 -sECVU -u 10.20.60.2 -i eth1 & # Working alternative
    
AO188
etc etc
    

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

    sudo ptpd -CMEU -u 10.20.20.2 -i eth5

on scexaoRTC

    sudo ptpd -sECVU -u 10.20.20.1 -i enp27s0f0

## scexaoCTRL - ao188rtc

On scexaoCTRL

    sudo ptpd -CMEU -u <IPao188rtc, otherIPs...> -i eth2

On ao188rtc

    sudo ptpd2 -sECVU -u <IPscexaoCTRL> -i em1

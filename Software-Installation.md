We assume here that the OS has been installed according to cacao guidelines.




# Network


## DNS issue (unsolved)

### Details

```
nslookup google.com
Server:		127.0.0.53
Address:	127.0.0.53#53

** server can't find google.com: SERVFAIL



nslookup google.com 133.40.168.71
Server:		133.40.168.71
Address:	133.40.168.71#53

Non-authoritative answer:
Name:	google.com
Address: 172.217.5.78
Name:	google.com
Address: 2607:f8b0:4007:80c::200e



more /etc/resolv.conf 
# This file is managed by man:systemd-resolved(8). Do not edit.
#
# This is a dynamic resolv.conf file for connecting local clients to the
# internal DNS stub resolver of systemd-resolved. This file lists all
# configured search domains.
#
# Run "resolvectl status" to see details about the uplink DNS servers
# currently in use.
#
# Third party programs must not access this file directly, but only through the
# symlink at /etc/resolv.conf. To manage man:resolv.conf(5) in a different way,
# replace this symlink by a static file or a different symlink.
#
# See man:systemd-resolved.service(8) for details about the supported modes of
# operation for /etc/resolv.conf.

nameserver 127.0.0.53
options edns0






resolvectl status
Global
       LLMNR setting: no
MulticastDNS setting: no
  DNSOverTLS setting: no
      DNSSEC setting: no
    DNSSEC supported: no
          DNSSEC NTA: 10.in-addr.arpa
                      16.172.in-addr.arpa
                      168.192.in-addr.arpa
                      17.172.in-addr.arpa
                      18.172.in-addr.arpa
                      19.172.in-addr.arpa
                      20.172.in-addr.arpa
                      21.172.in-addr.arpa
                      22.172.in-addr.arpa
                      23.172.in-addr.arpa
                      24.172.in-addr.arpa
                      25.172.in-addr.arpa
                      26.172.in-addr.arpa
                      27.172.in-addr.arpa
                      28.172.in-addr.arpa
                      29.172.in-addr.arpa
                      30.172.in-addr.arpa
                      31.172.in-addr.arpa
                      corp
                      d.f.ip6.arpa
                      home
                      internal
                      intranet
                      lan
                      local
                      private
                      test

Link 7 (enp27s0f1)
      Current Scopes: none
DefaultRoute setting: no
       LLMNR setting: yes
MulticastDNS setting: no
  DNSOverTLS setting: no
      DNSSEC setting: no
    DNSSEC supported: no

Link 6 (ens4f1)
      Current Scopes: none
DefaultRoute setting: no
       LLMNR setting: yes
MulticastDNS setting: no
  DNSOverTLS setting: no
      DNSSEC setting: no
    DNSSEC supported: no

Link 5 (enp27s0f0)
      Current Scopes: none
DefaultRoute setting: no
       LLMNR setting: yes
MulticastDNS setting: no
  DNSOverTLS setting: no
      DNSSEC setting: no
    DNSSEC supported: no

Link 4 (ens4f0)
      Current Scopes: none
DefaultRoute setting: no
       LLMNR setting: yes
MulticastDNS setting: no
  DNSOverTLS setting: no
      DNSSEC setting: no
    DNSSEC supported: no

Link 3 (enp1s0f1)
      Current Scopes: none
DefaultRoute setting: no
       LLMNR setting: yes
MulticastDNS setting: no
  DNSOverTLS setting: no
      DNSSEC setting: no
    DNSSEC supported: no

Link 2 (enp1s0f0)
      Current Scopes: none
DefaultRoute setting: no
       LLMNR setting: yes
MulticastDNS setting: no
  DNSOverTLS setting: no
      DNSSEC setting: no
    DNSSEC supported: no

```


```
Link 3 (enp1s0f1)
      Current Scopes: DNS
       LLMNR setting: yes
MulticastDNS setting: no
  DNSOverTLS setting: no
      DNSSEC setting: no
    DNSSEC supported: no
  Current DNS Server: 133.40.168.71
         DNS Servers: 133.40.143.201
                      133.40.168.71
```

### Workaround

If this is a server edition, it looks like systemd-resolved is conflicting with netplan.
trying:

    sudo systemctl disable systemd-resolved

overwriting file /etc/resolv.conf:

	nameserver 133.40.168.71
	nameserver 8.8.8.8

Add scexaortc in /etc/hosts





## x2go

    sudo apt install x2goserver
    sudo apt install --no-install-recommends lxde
    sudo apt install terminator

To increase number of desktops:

    sudo apt install wmctrl

And, from within x2go session:

    wmctrl -n 8


Destkop Preferences -> Appearance -> Background Color

Terminator -> right click -> Preferences -> Profiles -> Font : Monospace Regular 9



## Testing Latency

See section in OS performance setup / tuning

Can't install cpupower !






# Install cacao

Cacao and scripts:

    sudo apt-get install cmake libreadline-dev libncurses5-dev libfftw3-dev libgsl-dev flex bison
    mkdir src
    cd src
    git clone --recursive https://github.com/cacao-org/cacao cacao
    cd cacao
    git submodule foreach "(git checkout dev; git pull)"
    git checkout dev; git pull
    mkdir _build
    cd _build
    cmake ..
    sudo make install
    sudo ln -s /usr/local/bin/cacao /usr/local/bin/milk

Post installation:

    echo "/usr/local/lib" > usrlocal.conf
    sudo mv usrlocal.conf /etc/ld.so.conf.d/
    sudo ldconfig -v

# Install RTC computer scripts

    git clone https://github.com/scexao-org/Real-Time-Control
    ln -s /home/scexao/Real-Time-Control/bin bin


# Other tools and packages

    sudo apt-get install geany gparted

## GIT

    git config --global --user.email “my@email.com”
    git config --global --user.name “my name”
    git config credential.helper store
    
    
# DM driver


Download driver file bmc_linux_sdk_2.2.tbz2

    mkdir src/DMoptical
    mv bmc_linux_sdk_2.2.tbz2 ./src/DMoptical/
    cd src/DMoptical
    tar -jxvf bmc_linux_sdk_2.2.tbz2
    cd src

Changes source code:

~~~
 In drv/bmc_mdrv.c
- #include <asm/uaccess.h>
+ #include <linux/uaccess.h>

In drv/bmc_mdrv.c
-#include <sys/ioctl.h>
+#include <linux/ioctl.h>

In drv/bmc_mdrv.c
+#include <linux/uaccess.h>

In lib/bmc_mdlib.c
- #include <linux/ioctl.h>
+#include <sys/ioctl.h>

In tool/bmc_ltest.c
+ #include <sys/time.h>

~~~


Compile and install:

    make
    cd ../bin
    sudo insmod bmc_mdrv.ko
    sudo chmod o+rw /dev/bmc_mdrv*


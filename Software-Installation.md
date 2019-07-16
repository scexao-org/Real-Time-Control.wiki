We assume here that the OS has been installed according to cacao guidelines.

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


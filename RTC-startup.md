We assume here that the computer has already been configured (drivers and software installed etc..)

The main steps will be:
- [Boot computer](#boot)
- [Check/load/install NVIDIA driver](#nvidiadriver)
- [System Setup](#systemsetup)
- [Start user interface](#userinterface)


---




# 1. Booting computer {#boot}

- Boot using remove control / KVM
- Select boot kernel: 4.18.0-25-lowlatency

---
For new OS:


    sudo ip route del default


# 2. NVIDIA driver {#nvidiadriver}

Note: If the kernel has changed, you will need to recompile the kernel module (see section 2.2.). Otherwise, you simply need to ensure that the drivers are loaded.

## 2.1. Loading drivers

Try nvidia-smi. If OK (you should see list of GPUs after a few seconds) then skip this section.

If you see this message:

    > Failed to initialize NVML: Driver/library version mismatch

Then, uninstall kernel modules.

First, we should know which drivers are loaded.

    lsmod | grep nvidia

You may get

    > nvidia_uvm            634880  8
    > nvidia_drm             53248  0
    > nvidia_modeset        790528  1 nvidia_drm
    > nvidia              12312576  86 nvidia_modeset,nvidia_uvm

Our goal is to unload nvidia mod, so we should unload the module depend on nvidia

    sudo rmmod nvidia_drm
    sudo rmmod nvidia_modeset
    sudo rmmod nvidia_uvm

Then, unload nvidia

    sudo rmmod nvidia

If you get an error like 

    > rmmod: ERROR: Module nvidia is in use

this indicates that the kernel module is in use, you should kill the process that using the kmod:

    sudo lsof /dev/nvidia*

and then kill those process, then continue to unload the kmods


Confirm you successfully unload those kmods

    lsmod | grep nvidia

You should get nothing, then confirm you can load the correct driver

    nvidia-smi

you should get the correct output

## 2.2. Recompiling drivers

Trying with 410.93 (per nvidia website download instruction on Feb 17, 2019), and .run install script

Unpack and install:

    cd ~/soft/nvidia
    ./NVIDIA-Linux-x86_64-410.93.run -x
    cd NVIDIA-Linux-x86_64-410.93
    sudo -i
    cd /home/scexao/soft/nvidia/NVIDIA-Linux-x86_64-410.93/
    export IGNORE_PREEMPT_RT_PRESENCE=1
    ./nvidia-installer

Answer the following questions:

    > Register kernel module: NO
    > Unable to find 32bit install: OK
    > Run Xconfig: NO


NOTE: If encountering installation issues, might need to uninstall and try again:

    sudo ./nvidia-installer --uninstall


# 3. Setup system {#systemsetup}

## 3.1. System configuration

The script will configure the system for high performance.

    cd ~/AOloop/AOloop0/userScripts/
    ./SystemConfig

## 3.2. Pyramid camera

Run, on scexaoPCAM computer:

    ocamstart

## 3.3. cacao processes

    cd ~/AOloop
    source cacaovars.SCExAOPyWFS.bash
    cacao_setup

start fpsCTRL and start dmcomb process

    fpsCTRL

Type "R" (for run) in dmcomb entry, then "x" to exit

Note: if dmcomb refuses to start due to missing dmvolt stream, exit fpsCTRL ("x"), create dmvolt stream and restart fpsCTRL. To create the stream:

    cacao
    creaimshm dmvolt 50 50
    exitCLI



## 3.3. MEMS DM

    dmrestart-new





# 4. Start user interface {#userinterface}

Start x2go session from your console/computer.

    cd AOloop/AOloop0
    cacao.tmux

The multi-pane cacao control window should appear.




**We assume here that the OS has been installed according to cacao guidelines.**


# 0. Download install script

### Configure git

    # sudo apt install git # git ships with recent Ubuntus
    git config --global user.email "scexaoRTC@naoj.org”
    git config --global user.name “scexaoRTC”
    git config credential.helper store

### Get RTC computer scripts and files

Now its time to clone this repository. Perform the instructions from the README.md:

    git clone https://github.com/scexao-org/Real-Time-Control

Add to file .profile:

```
if [ -f $HOME/.profile_scexaoRTC ]; then
    . $HOME/.profile_scexaoRTC
fi
```

# 1. Install GPU tools

If not already done, install nvidia drivers and CUDA:
Cacao instructions for [GPU tools install](https://github.com/cacao-org/cacao/wiki/GPU-tools).

This can be helpfully done using the script:

	Real-Time-Control/scripts/installNvidia_CUDA_MAGMA
	
**FIRST** check the script header for URLs / version numbers for the packages.

You'll have to reboot after the first step of the script (blacklisting nouveau).  
At the end, it's recommended to reboot again, then check:

- `nvidia-smi` works
- `lsmod | grep nouveau` returns nothing
- Execute a few of the CUDA samples as recommended on [GPU tools install](https://github.com/cacao-org/cacao/wiki/GPU-tools).


# 2. Run system install script

Then run install script:

    ./scexaoRTCinstall

The script will install a number of packages, configure the network interface and install the DM driver.
It will ask for a gpg passphrase for security-critical stuff that's backed in the repo. If it's lost, you'll have to manually run the steps in confinstall from what you find on the previous RTC install.

Key directories and files used for the deployment are listed below.
Sources are all located under directory $HOME/Real-Time-Control/, which is cloned from github repo.

Source                   |  Description                  | Deployment destination
-----------------------------|--------------------------------------|----------------
./scexaoRTCinstall   | Main Install script          | Executed to run deployment
./scripts/                | Install scripts                 | Misc install scripts 
./bin/       | Misc executable scripts  | copied to $HOME/scexaoRTCbin/
./conf/     | Configuration files          | Deployed by confinstall script
./conf/confinstall | configuration deployment script | Executed by main install script
./prog/    | Misc programs and drivers | Compiled and deployed by main install script
./src/       | Source code and libs         | 




Log out, and log back in.



# 3. Install and configure cacao

Now embedded in `scexaoRTCinstall` script
    



# 3. Remote access

## When first connecting with x2go

And, from within x2go session:

    wmctrl -n 8


Destkop Preferences -> Appearance -> Background Color

Terminator -> right click -> Preferences -> Profiles -> Font : Monospace Regular 9




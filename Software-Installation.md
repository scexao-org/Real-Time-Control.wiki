We assume here that the OS has been installed according to cacao guidelines.



# 1. Download and run system install script

### Install git

    sudo apt install git
    git config --global --user.email “my@email.com”
    git config --global --user.name “my name”
    git config credential.helper store

### Get RTC computer scripts and files

    git clone https://github.com/scexao-org/Real-Time-Control

Add to file .profile:

```
if [ -f $HOME/.profile_scexaoRTC ]; then
    . $HOME/.profile_scexaoRTC
fi
```
Then run install script:

    ./scexaoRTCinstall

The script will install a number of packages, configure the network interface and install the DM driver.

Key directories and files used for the deployment are listed below.
Sources are all located under directory $HOME/Real-Time-Control/, which is cloned from github repo.

Source                   |  Description                  | Deployment destination
-----------------------------|--------------------------------------|----------------
./scexaoRTCinstall   | Main Install script          | Executed to run deployment
./scripts/                | Install scripts                 | Misc install scripts 
./scexaoRTCbin/       | Misc executable scripts  | copied to $HOME/scexaoRTCbin/
./scexaoRTCconf/     | Configuration files          | Deployed by confinstall script
./scexaoRTCconf/confinstall | configuration deployment script | Executed by main install script
./scexaoRTCprog/    | Misc programs and drivers | Compiled and deployed by main install script
./scexaoRTCsrc/       | Source code and libs         | 




Log out, and log back in.



# 2. Install GPU tools

See cacao instructions for [GPU tools install](https://github.com/cacao-org/cacao/wiki/GPU-tools).



# 3. Install and configure cacao


    cd ~
    ./Real-Time-Control/scripts/cacao-install
    



# 3. Remote access

## When first connecting with x2go

And, from within x2go session:

    wmctrl -n 8


Destkop Preferences -> Appearance -> Background Color

Terminator -> right click -> Preferences -> Profiles -> Font : Monospace Regular 9




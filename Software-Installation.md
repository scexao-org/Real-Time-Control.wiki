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

The script will install a number of packages, configure the network interface, install cacao (without GPU support for now), and install the DM driver.

Key directories and files used during the deployment are:

Directory                                                    |  Description
------------------------------------------------------------------|----------------
$HOME/Real-Time-Control/                           | Sources, cloned from github
$HOME/Real-Time-Control/scexaoRTCinstall   | Install script
$HOME/Real-Time-Control/scexaoRTCbin       | Misc executable scripts
$HOME/Real-Time-Control/scexaoRTCconf     | Configuration files
$HOME/Real-Time-Control/scexaoRTCprog    | Misc programs and drivers
$HOME/Real-Time-Control/scexaoRTCsrc       | Source code






Log out, and log back in.



# 2. Install GPU tools

See cacao instructions for [GPU tools install](https://github.com/cacao-org/cacao/wiki/GPU-tools).



# 3. Remote access

## When first connecting with x2go

And, from within x2go session:

    wmctrl -n 8


Destkop Preferences -> Appearance -> Background Color

Terminator -> right click -> Preferences -> Profiles -> Font : Monospace Regular 9




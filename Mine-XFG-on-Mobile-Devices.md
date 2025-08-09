# Guide for Mining Fuego on mobile Devices 
_( _written by absdroid#9040 , oct 2021 ,  [join Discord](https://discord.gg/RbbTvPqZ55)_ )_

**Platform:** Android only, preferably with an ARM processor, anything upto 5 years (and older should work). I have been using a device that is 5 years old.

**Rationale:** Give life to those old devices in your cupboard and earn some Fuego in the process!

**Root required:** No

**Proficiency:** Easy, just follow the steps below, does take a little time to setup though.

### Steps Part 1:
 
1) Download an app called Termux and install it on your Android device. 
   [Termux from GooglePlayStore](https://play.google.com/store/apps/details?id=com.termux)

2) Surprisingly, no specific permissions are requested by the app on launch.
   At the terminal $ type the following:

   apt-get update

   Once the command instruction has complete type:

3) Next type in:

   apt-get upgrade

   You will be asked if you would like to continue the download/ upgrade type in the response:

   Yes or y

4) During the upgrade, you will be asked the question:

   Configuration file '/data/data/com.termux/files/usr/etc/motd'

   What would you like to do about it ?  Your options are:
   Y or I  : install the package maintainer's version
   N or O  : keep your currently-installed version

   At this question, select to keep default with the response:

   N

5) You will probably be asked the same question but for a different configuration file,

   At this point respond with N again.

6) Now install the following Linux tools and respond with Yes after each acceptance question:

   apt-get install wget

   Yes

   apt-get install proot

   Yes

   apt-get install git 

### Steps Part 2

7) Download the Ubuntu Tool and move into the new Directory, making the Ubuntu Tool executable

   git clone git://github.com/MFDGaming/ubuntu-in-termux.git

   cd ubuntu-in-termux

   chmod +x ubuntu.sh

8) Start the Ubuntu Tool

   ./ubuntu.sh

   At this point it will ask you if you want to install Ubuntu, the following yes response is case sensitive:

   Y

   The installation has been completed! You can now launch Ubuntu with ./startubuntu.sh

   Update the tool, using the following:

   apt update
   apt upgrade

   Confirm the instruction with Yes, Y

9) Install the required libraries

   apt-get install git build-essential cmake libuv1-dev libmicrohttpd-dev libssl-dev libhwloc-dev

   Y

10) Download and prepare XMRIG

    git clone https://github.com/xmrig/xmrig.git

    I would typically use && and combine commands in Linux, but this doesn't work well with Ubuntu in Termux therefore run individually:

    cd xmrig

    mkdir build

    cd build

    cmake ..

    make

    If you get an error, rerun the cmake command above and make again.

11) Start mining!

    ./xmrig --algo=cn/upx2 -o crypto.su:3010 --user=walletaddress 


_wrote by absdroid#9040 , oct 2021 ,  [join Discord](https://discord.gg/RbbTvPqZ55)_

===================================================

### Alternative instructions
Additional mobile mining instructions written by HighVoltage_557 [join Discord](https://discord.gg/RbbTvPqZ55)

Requirements: Install termux terminal emulator or similar like userland. Fdroid version recommended.

1) To compile xmrig on your android device, use the following commands:
```
cd
apt update && apt upgrade
apt install git proot cmake nano
git clone https://github.com/xmrig/xmrig.git
cd xmrig && mkdir build && cd build
cmake -DWITH_HWLOC=OFF ..
make
```
2) To start mining type the following command:
```
cd && cd xmrig/build && ./xmrig -a cn/upx2 -o crypto.su:3010 -u Address -p WorkerName  
```

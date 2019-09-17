# How to setup the project from scratch
## Hardware Required
Starting off, the following hardware is required for this project (other hardware may be used but only the following hardware is supported and tested):
* Raspberry Pi 3 Model B
* 8GB or larger Class 10 MicroSD Card
* Raspberry Pi Official 7" Touchscreen
* Peripherals (Keyboard, Mouse, MicroUSB cables for power)

(optional)
* Touchscreen Case
* USB Battery Pack with at least 2A output (for portable setups)

## Software Required (this tutorial should cover installing all of this)
* Python 3 (probably already installed)
* Node JS
* Kivy (Python graphical library)

## Some Basics
It's really best to try these steps on a fresh raspbian install

If you are new to unix-like operating systems it might be useful to familiarize yourself with basic [unix commands](https://www.tjhsst.edu/~dhyatt/superap/unixcmd.html)

Also you can use any text editor but this tutorial assumes vim, here is a basic [VIM tutorial](https://linuxconfig.org/vim-tutorial)

## Operating System Installation
Download Raspbian Image from [here](https://downloads.raspberrypi.org/raspbian_latest) (you need the raspbian with desktop version)

Then follow these instructions [from the Raspberry Pi Foundation](https://www.raspberrypi.org/documentation/installation/installing-images/)

## Setting up the Pi for the Mimic project

These commands are all done from a terminal, if your Pi does not boot into a terminal window, open a terminal window by selecting the terminal shortcut (menu -> accessories -> terminal) or Crtl-Alt-T
 
### 1.) Expand Filesize 

```bash
    sudo raspi-config
```
(Note this may not be an option on some Pi setups).

Using arrow keys -> Select ```Expand Filesize``` click ```Ok``` Select ```Finish``` 
The system will ask if you want to reboot, select ```Yes```
Once the Pi is back running, open a terminal window and enter these commands:
```bash
    sudo apt-get update
```
```bash
    sudo apt-get -y upgrade
```
(might not fetch all the archives, this is probably fine)
```bash
    sudo reboot
```
### 2.) Install Vim (or use whatever other inferior editor you want)
```bash
    sudo apt-get install vim
```
It will ask if you want to continue, select Y (yes). 
### 3.) Check if Python3 is installed
```bash
    python3 --version
```
If not:
```bash
    sudo apt-get install python3
```
### 4.) Install Node JS and NPM
```bash
    curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
```
```bash
    sudo apt-get install -y nodejs
    sudo apt-get install npm
```
### 5.) Install git and clone repo.
```bash
    sudo apt-get install git-all
```
Select Y (yes) when it asks if you want to continue.
```bash
    git clone https://github.com/ISS-Mimic/Mimic.git/
```
### 6.) Install Lightstreamer and dependencies in home directory.
```bash
    sudo npm install lightstreamer-client
```
### 7.) Install nodeJS sqlite3 module and sqlite software

So this was the most infuriating step of the whole process as for some reason this step just does not like to cooperate. 

```bash
    sudo npm install sqlite3
```

If the previous command doesn't work try (just loops over and over without ending, Ctrl-C to kill it): 
```bash
    sudo npm install --unsafe-perm sqlite3
``` 

If it still doesn't work, you can change to a superuser and try it again

```bash
    sudo su
    sudo npm install sqlite3
```
If that works, exit super user by press Control D

Now install general sqlite3
```bash
    sudo apt-get install sqlite3
```

### 8.) Install kivy
Instructions below copied from [Kivy Raspberry Pi Setup](https://kivy.org/docs/installation/installation-rpi.html) <- Double check these steps, they might have changed since I copied them. The kivy website steps take precedence over my copied lines. 

Install the dependencies:
```bash
sudo apt-get update
```
```bash
sudo apt-get install libsdl2-dev libsdl2-image-dev libsdl2-mixer-dev libsdl2-ttf-dev \
   pkg-config libgl1-mesa-dev libgles2-mesa-dev \
   python-setuptools libgstreamer1.0-dev git-core \
   gstreamer1.0-plugins-{bad,base,good,ugly} \
   gstreamer1.0-{omx,alsa} python-dev libmtdev-dev \
   xclip xsel
```
Press ```Y``` ```Enter``` when prompted if you want to continue.

Install a new enough version of Cython:
```bash
sudo pip3 install -U Cython==0.28.2
```
Install Kivy globally on your system:
```bash
sudo pip3 install git+https://github.com/kivy/kivy.git@master
```
Or build and use kivy inplace (best for development):
```bash
git clone https://github.com/kivy/kivy
cd kivy
make
echo "export PYTHONPATH=$(pwd):\$PYTHONPATH" >> ~/.profile
source ~/.profile
```
Configure the touchscreen input
```bash
    vim ~/.kivy/config.ini
```
Delete all the lines in the ```[input]``` section and replace with these:
```bash
mouse = mouse
mtdev_%(name)s = probesysfs,provider=mtdev
hid_%(name)s = probesysfs,provider=hidinput
```
### 9.) Install Python dependencies
```bash
    pip3 install bs4
    pip3 install ephem
    pip3 install pytz
```
Press ```Y``` ```Enter``` when prompted if you want to continue.

### 10.) Update the video memory split setting.
```bash
    sudo vim /boot/config.txt
```
Add this line to the end of the file (or change the line if it exists)
```bash
    gpu_mem=256
```

## Run the Program!
Before running the program you should make sure you have the latest version of the code
```bash
    cd /home/pi/Mimic/Pi/
```
```bash
    git pull
```
The Mimic program interfaces with the server that receives the actual ISS telemetry. Whenever a telemetry value is updated, ISS_Telemetry.js updates the SQLite database (iss_telemetry.db) with the new value. The Python GUI.py app retrieves these values from the database and displays them to the user.

### Launch GUI.py
Now is finally the time to launch the main program! 
```bash
    python3 GUI.py
```
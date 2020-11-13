# Requirements

## Hardware
Starting off, the following hardware is required for this project (other hardware may be used but only the following hardware is supported and tested):
* Raspberry Pi 4 (we use the 4gb option, but probably not required)
* 8GB or larger Class 10 MicroSD Card
* Raspberry Pi Official 7" Touchscreen
* Peripherals (Keyboard, Mouse, MicroUSB cables for power)
(optional)
* Touchscreen Case
* USB Battery Pack with at least 2A output (for portable setups)

## Software (this tutorial covers installing all of this)
* Python 3 (probably already installed)
* Node JS
* Kivy (Python graphical library)

# Option 1 - Pre-configured Raspberry Pi Mimic Image

## The easiest method to install the Mimic program is to simply copy our pre-configured Raspberry Pi Image from [here](https://sourceforge.net/projects/iss-mimic/files/).

The image was created on a 4GB Raspberry Pi 4. The Image should be installed on a 16GB or larger Class 10 MicroSD Card.

Using an SD card etching program ([the Raspberry Pi Imager is great](https://www.raspberrypi.org/downloads/)), you can either select our pre-configured image or plan to install their default Raspbian image and set things up from scratch (details below). Select which SD card to install it on. Once it has finished writing to the SD card, you can eject it and then plug it into the Pi. If you used our pre-configured image, everything should be all setup once this is done!

# Option 2 - Setup the project from scratch

## Some Basics
It's really best to try these steps on a fresh Raspbian install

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
### 3.) Check if Python3 is installed (probably is)
```bash
    python3 --version
```
If not:
```bash
    sudo apt-get install python3
```
### 4.) Install Node JS and NPM and Sqlite3
```bash
    curl -sL https://deb.nodesource.com/setup_12.x | sudo -E bash -
```
```bash
    sudo apt-get install -y nodejs
    sudo apt-get install npm
    sudo apt-get install sqlite3
```
### 5.) Clone our git repository.
```bash
    git clone https://github.com/ISS-Mimic/Mimic.git/
```
### 6.) Install Lightstreamer and dependencies in home directory.
```bash
    sudo npm install lightstreamer-client
```
### 7.) Install nodeJS sqlite3 module and sqlite software

You'll have a folder in /home/pi called node_modules. In order to install the sqlite3 package you need to change the permissions on that folder like so:

```bash
    sudo chown -R pi /home/pi/node_modules
``` 

If your username is something other than pi, use that in place of pi in the previous command. Now this next command should work (may take a few minutes):

```bash
    npm install sqlite3
```

### 8.) Install python libraries.
```bash
    sudo pip3 install ephem 
    sudo pip3 install pytz
    sudo pip3 install matplotlib
    sudo apt-get -y install python3-mpltoolkits.basemap --fix-missing
    sudo pip3 install autobahn
    sudo pip3 install twisted
    pip3 install pyudev
```

### 9.) Install kivy
Follow the steps listed here: [Kivy Raspberry Pi Setup](https://kivy.org/docs/installation/installation-rpi.html)
Pay special attention to the part about replacing all "python" commands with "python3"

Once kivy is installed, you need to edit the kivy config file to make it look nice on the Pi Touchscreen. From my experience, kivy needs to run first before the file/directory are created. So fire up a kivy example or Mimic (python3 GUI.py from the Mimic/Pi folder). Replace the kivy config file (~/.kivy/config.ini) with the one we have (or copy the changes) [Kivy Config File](https://github.com/ISS-Mimic/Mimic/blob/master/Pi/config.ini)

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
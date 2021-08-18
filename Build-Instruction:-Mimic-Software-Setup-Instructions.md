# Requirements

## Hardware
Other hardware than listed below may be used, but only the following hardware is supported and tested:
* Raspberry Pi 4 (we use the 4GB option, but that's probably not required)
* 8GB or larger Class 10 MicroSD Card
* Raspberry Pi Official 7" Touchscreen
* Peripherals (Keyboard, Mouse, MicroUSB cables for power)
* Touchscreen Case - optional, but really nice to have
* USB Battery Pack with at least 2A output - for portable setups - optional

## Software (this tutorial covers installing all of this, and it takes about an hour)
* Python 3 (probably already installed)
* Node JS
* Kivy (Python graphical library)

# Option 1 - Pre-configured Raspberry Pi Mimic Image

## The easiest method to install the Mimic program is to simply copy our pre-configured Raspberry Pi Image from [here](https://sourceforge.net/projects/iss-mimic/files/).

The image was created on a 4GB Raspberry Pi 4. The Image should be installed on a 16GB or larger Class 10 MicroSD Card.

Using an SD card etching program ([the Raspberry Pi Imager is great](https://www.raspberrypi.org/downloads/)), you can either select our pre-configured image or plan to install their default Raspbian image and set things up from scratch (details below). Select which SD card to install it on. Once it has finished writing to the SD card, you can eject it and then plug it into the Pi. If you used our pre-configured image, everything should be all setup once this is done! It takes about 15 minutes to do this but will vary depending on your hardware.

# Option 2 - Setup the project from scratch

## Some Basics
It's really best to try these steps on a fresh Raspbian install.

If you are new to Unix-like operating systems it might be useful to familiarize yourself with basic [Unix commands](https://www.tjhsst.edu/~dhyatt/superap/unixcmd.html).

Also you can use any text editor but this tutorial assumes vim. Here is a basic [VIM tutorial](https://linuxconfig.org/vim-tutorial).

## Operating System Installation
Follow these instructions [from the Raspberry Pi Foundation](https://www.raspberrypi.org/documentation/installation/installing-images/) to install Raspbian. If you use the Imager on their site, you don't need to download the Raspbian image separately. It takes about 15 minutes to do this but will vary depending on your hardware.

## Setting up the Pi for the Mimic project

The setup commands are all done from a terminal. If your Pi does not boot into a terminal window, open a terminal window by selecting the terminal shortcut (Menu -> Accessories -> Terminal) or Ctrl-Alt-T.

Note: The default password for Raspbian images is raspberry. The username is pi. Sometimes there may be no password at all. But we recommend you add a password of your own because it is much more secure that way. You can do it via the command line, or you can go to Menu -> Preferences -> Raspberry Pi Configuration -> System -> Change Password.

### Setup script

**If you want to use our setup script, you can avoid having to run most of the setup steps yourself manually. It will even set up Kivy for you.**

**If you want to use our script, do steps 1, 2, and then 6.** Basically, you need to make sure your packages are up to date and that python3 is installed. Then you need to clone our repository so you have a copy of our setup script. Once you've done all that, go to our repository and run setup.py. It takes about 20 minutes to run the script (or longer if your internet is not very fast, or if you run into issues and have to start the script over again.) **If a package fails to install and the script fails, just try running the script again to see if it gets past that step on the second try.** Worst case, you can execute the command yourself manually and then try the script again -- or just continue on to the steps below. It won't hurt to try to do the commands more than once.

```bash
    cd ~/Mimic
    python3 setup.py
```
 
### 1.) Update existing packages

This may take about 15 minutes (or more) if you've never updated your Pi before.

Open a terminal window and enter these commands:
```bash
    sudo apt update
    sudo apt -y upgrade
    sudo reboot
```
### 2.) Check if Python3 is installed (should be if it's a standard Raspbian image)
```bash
    python3 --version
```
If not:
```bash
    apt -y install python3
```

### 3.) Install vim, Node JS and Sqlite3
```bash
    apt -y install vim nodejs sqlite3
```
### 4.) Run this curl command to install npm with the right version
```bash
curl https://www.npmjs.com/install.sh | sudo sh
```
### 5.) Install Lightstreamer and dependencies in the home directory
```bash
    npm install lightstreamer-client
```
### 6.) Clone our git repository.
```bash
    cd ~
    git clone https://github.com/ISS-Mimic/Mimic.git/
```
### 7.) Finish setting up SQLite3

```bash
    npm install sqlite3
``` 

### 8.) Install Python libraries
```bash
    pip3 install ephem pytz matplotlib autobahn twisted pyudev
```

### 9.) Install python3-mpltoolkits.basemap and numpy
```bash
    apt -y install python3-mpltoolkits.basemap --fix-missing
    apt -y install python3-numpy
```
 
### 10.) Install Kivy
See their page for more info, but if you follow their instructions, make sure to replace all python commands with python 3: [Kivy Raspberry Pi Setup](https://kivy.org/docs/installation/installation-rpi.html)

```bash
sudo apt -y install libsdl2-dev libsdl2-image-dev libsdl2-mixer-dev libsdl2-ttf-dev pkg-config libgl1-mesa-dev libgles2-mesa-dev python3-setuptools libgstreamer1.0-dev git-core gstreamer1.0-plugins-bad gstreamer1.0-plugins-base gstreamer1.0-plugins-good gstreamer1.0-plugins-ugly gstreamer1.0-omx gstreamer1.0-alsa python3-dev libmtdev-dev xclip xsel libjpeg-dev
python3 -m pip install --upgrade --user pip setuptools
python3 -m pip install --upgrade --user Cython==0.29.10 pillow
python3 -m pip install --user kivy
```

Once Kivy is installed, you need to run Kivy so that it finishes its setup. You can run one of the example projects mentioned on their page. Or you can just import it into python once to make it work.

```bash
python3 -c "import kivy"
```

Once you've run Kivy, you need to edit the Kivy config file it created to make it look nice on the Pi Touchscreen. Replace the Kivy config file (~/.kivy/config.ini) with the one we have (or copy the changes listed) [Kivy Config File](https://github.com/ISS-Mimic/Mimic/blob/master/Pi/config.ini). As explained on their page, you need to make sure these 3 lines are in the [input] section:

```bash
mouse = mouse
mtdev_%(name)s = probesysfs,provider=mtdev
hid_%(name)s = probesysfs,provider=hidinput
```

## Run the Program!
Before running the program you should make sure you have the latest version of the code
```bash
    cd ~/Mimic/Pi/
    git pull
```
The Mimic program interfaces with the server that receives the actual ISS telemetry. Whenever a telemetry value is updated, ISS_Telemetry.js updates the SQLite database (iss_telemetry.db) with the new value. The Python GUI.py app retrieves these values from the database and displays them to the user.

### Launch GUI.py
Now is finally the time to launch the main program! From ~/Mimic/Pi, run the following:
```bash
    python3 GUI.py
```
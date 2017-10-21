After you have the Raspberry Pi 3 and have a clean Raspbian image installed on the SD boot up the pi by plugging in the power. Once the pi is running, follow these instructions to install the ISS mimic program.

1.) Expand Filesize (Note this may not be an option on some.) and Reboot
```bash
    sudo raspi-config
```
```bash
    sudo apt-get update
```
```bash
    sudo apt-get -y upgrade
```
```bash
    sudo reboot
```
2.) Enable I2C
```bash
    sudo raspi-config
```
Select ```Interfacing Options``` and change ```I2C Enabled``` to ```Yes```
3.) Install Vim
```bash
    sudo apt-get install vim
```
4.) Install Node JS
```bash
    curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
```
```bash
    sudo apt-get install -y nodejs
```
5.) Install git and clone repo.
```bash
    sudo apt-get install git-all
```
```bash
    git clone https://github.com/ISS-Mimic/Mimic.git
```
6.) Install Lightstreamer and dependencies in home directory.
```bash
    cd
```
```bash
    sudo npm install lightstreamer-client
```
7.) Install sqlite3
```bash
    sudo npm install sqlite3
```
If the previous command doesn't work try: 
```bash
    sudo npm install --unsafe-perm sqlite3
``` 
8.) Install kivy
Instructions below copied from [Kivy](https://kivy.org/docs/installation/installation-rpi.html)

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
   xclip
```
Install a new enough version of Cython:
```bash
sudo pip install -U Cython==0.25.2
```
Install Kivy globally on your system:
```bash
sudo pip install git+https://github.com/kivy/kivy.git@master
```
Or build and use kivy inplace (best for development):
```bash
git clone https://github.com/kivy/kivy
```
```bash
cd kivy
```
```bash
make
```
```bash
echo "export PYTHONPATH=$(pwd):\$PYTHONPATH" >> ~/.profile
```
```bash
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
9.) Install python naked.toolshed.shell
```bash
    sudo pip install Naked
```
10.) Install BeautifulSoup
```bash
    sudo apt-get install python-bs4
```
11.) Install tweepy
```bash
    sudo apt-get install python-tweepy
```
12.) Update the video memory split split
```bash
    sudo vim /boot/config.txt
```
Add this line to the end of the file (or change the line if it exists)
```bash
    gpu_mem=256
```

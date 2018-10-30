`sudo shutdown now`&nbsp;&nbsp;#Shutdown

`sudo rebooot`&nbsp;&nbsp;#Reboot

`sudo halt`&nbsp;&nbsp;#Works like shutdown

`cd <foldername>`&nbsp;&nbsp;#Make folder current

`ls`&nbsp;&nbsp;#View files and folders list in current directory

`mkdir <foldername>`&nbsp;&nbsp;#Create folder

`rm -r <foldername>`&nbsp;&nbsp;#Remove folder

`sudo cp <sourcefilename> <destinationfilename>`&nbsp;&nbsp;#Copy file to destination folder

`journalctl -xe`&nbsp;&nbsp;#View system log

`dmesg`&nbsp;&nbsp;#View system output console

`sudo systemctl daemon-reload`&nbsp;&nbsp;#Reload linux services/deaemons with new settings

`netstat -an`&nbsp;&nbsp;#Look used ports

`sudo apt-get update`&nbsp;&nbsp;#Update packages list

`sudo apt-get dist-upgrade`&nbsp;&nbsp;#Upgrade installed packages

`sudo pkill -f scriptname.py`&nbsp;&nbsp;#Kill python process or another process

`sudo adduser <username> <groupname>`&nbsp;&nbsp;#Add user into group

`groups <username>`&nbsp;&nbsp;#View groups list for user

`sudo chmod 774 scriptname.py`&nbsp;&nbsp;#Add executable permissions for some python script

`wget https://linktopackage/packagename.deb`&nbsp;&nbsp;#Download package and save package into current directory

`sudo dpkg -i packagename.deb`&nbsp;&nbsp;#Install software from the package
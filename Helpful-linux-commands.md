`sudo shutdown now`&nbsp;&nbsp;#Shutdown

`sudo rebooot`&nbsp;&nbsp;#Reboot

`sudo halt`&nbsp;&nbsp;#Works like shutdown

##### File System commands
`cd <foldername>`&nbsp;&nbsp;#Make folder current

`ls`&nbsp;&nbsp;#View files and folders list in current directory

`mkdir <foldername>`&nbsp;&nbsp;#Create folder

`rm -r <foldername>`&nbsp;&nbsp;#Remove folder

`sudo cp <sourcefilename> <destinationfilename>`&nbsp;&nbsp;#Copy file to destination folder

##### Show system logs
`journalctl -xe`&nbsp;&nbsp;#View system log

`dmesg`&nbsp;&nbsp;#View system output console

`netstat -an`&nbsp;&nbsp;#Look used ports

##### Update OSMC from command line
`sudo apt-get update`&nbsp;&nbsp;#Update packages list

`sudo apt-get dist-upgrade`&nbsp;&nbsp;#Upgrade installed packages

`wget https://linktopackage/packagename.deb`&nbsp;&nbsp;#Download package and save package into current directory

`sudo dpkg -i packagename.deb`&nbsp;&nbsp;#Install software from the package

##### Users Management
`passwd`&nbsp;&nbsp;#Change password

`sudo passwd root`&nbsp;&nbsp;#Enable root access

`sudo adduser <username> <groupname>`&nbsp;&nbsp;#Add user into group

`groups <username>`&nbsp;&nbsp;#View groups list for user

`sudo chmod 774 scriptname.py`&nbsp;&nbsp;#Add executable permissions for some python script

##### Enable/Disable service, Start/Stop/Restart, View service executing status
```
sudo pkill -f scriptname.py
sudo systemctl enable <servicename>
sudo systemctl disable <servicename>
sudo systemctl start <servicename>
sudo systemctl status <servicename>
sudo systemctl stop <servicename>
sudo systemctl restart <servicename>
sudo systemctl daemon-reload
```

Keep script running after logout in the terminal

`nohup python fancontrol.py &`
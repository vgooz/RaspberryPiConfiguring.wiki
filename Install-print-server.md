## Install and configure simple print server for raw printing

Install print server

`sudo apt-get install p910nd`

Configure USB printer

`sudo nano /etc/default/p910nd`

```
P910ND_NUM=0
P910ND_OPTS="-f /dev/usb/lp0"
P910ND_START=1
```
`sudo service p910nd restart`

Check printer state

`ps -e | grep p910`
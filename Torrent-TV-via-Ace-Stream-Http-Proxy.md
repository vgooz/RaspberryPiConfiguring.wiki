## Configure Torrent TV watching with using HTTP Proxy over Ace Stream.

It enables possibility watch TV from different devices in your local network at the same time.

You need to install ACE Stream service first. How to do it, see [Torrent TV with ACE Stream using](https://github.com/vgooz/RaspberryPiConfiguring/wiki/Torrent-TV-with-ACE-Stream-using.)

Install AceHttpProxy

```
sudo apt-get install python-psutil python-gevent python-pip vlc
sudo pip install requests --upgrade
sudo git clone https://github.com/AndreyPavlenko/aceproxy.git /opt/aceproxy
```

Configure proxy to run as daemon service

```
sudo cp /opt/aceproxy/systemd/aceproxy.service /etc/systemd/system
sudo systemctl enable aceproxy
sudo systemctl start aceproxy
sudo systemctl status aceproxy
```
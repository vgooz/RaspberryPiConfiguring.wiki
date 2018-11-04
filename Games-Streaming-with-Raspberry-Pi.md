## Configure Raspberry Pi for games streaming with using moonlight

Install drivers for Xbox360 game pad

`sudo apt-get install xboxdrv`

Install moonlight-embedded

```
sudo nano /etc/apt/sources.list
deb http://archive.itimmer.nl/raspbian/moonlight jessie main
wget http://archive.itimmer.nl/itimmer.gpg
sudo apt-key add itimmer.gpg
sudo nano /etc/apt/sources.list
deb http://archive.raspbian.org/raspbian jessie main contrib non-free
wget https://archive.raspbian.org/raspbian.public.key
sudo apt-key add raspbian.public.key
sudo apt-get update
sudo apt-get install moonlight-embedded
rm itimmer.gpg
rm raspbian.public.key
```

Install Luna Kodi Addon to enable streaming from media center Kodi.
You can download addon in .zip file from [here](https://github.com/wackerl91/luna/releases)

Create map file for your game pad.

`moonlight map xbox360.map -input /dev/input/event0`  
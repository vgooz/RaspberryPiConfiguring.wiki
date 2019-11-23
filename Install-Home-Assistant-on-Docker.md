## Install Home Assistant on Docker Europe/Kiev

`docker run --init -d --name="home-assistant" -e "TZ=Europe/Kiev" -v /home/osmc/homeassistant:/config --net=host homeassistant/raspberrypi3-homeassistant:stable`
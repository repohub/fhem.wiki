## Introduction

This is my smarthome automation documentation. Since I'm working with different smart home applications like openhub or fhem quite a while, I believe there is some helpful content to provide. So please enjoy. In this documentation I provide my [fhem](https://wiki.fhem.de/wiki/Hauptseite) collection.

Recently I got the chance to setup a smarthome for a new build house with two separate flats. Feature request in the beginning where like
* Automatic roller shutter
* Window open contacts
* Simple usage for even elderly people
* Low energy consumption

## Technical setting
(documentation in progress)
In my setting I use a Raspberry Pi 1B as main system, therefore I have chosen fhem because of its low requirements. 
The user terminals in the flats are either another Raspberry Pi 3 with touchdisplay or simple tablets.
Everything is connected via LAN or WLAN.

<img src="https://raw.githubusercontent.com/repohub/fhem/main/wiki_pictures/verteilerschrank_basic2.jpg" height="600">

## My modules
* [Roller shutter and window contact](https://github.com/repohub/fhem/wiki/Roller-shutter-and-window-contacts)
* [Abfallkalender / Garbage collection calendar](https://github.com/repohub/fhem/wiki/Garbage-collection-calendar)
* [Mijia Bluetooth Thermometer and Humidity](https://github.com/repohub/fhem/wiki/Mijia-Bluetooth-Thermometer-and-Humidity)
* Telegram Bot (Younger people always forget to bring out the garbage for collection)
* Weather (Elderly people love weather forecast)
* Departure BVG (documentation in progress)

## Page overview
![FTUI start page](https://github.com/repohub/fhem/raw/main/wiki_pictures/fhem_home.png)<br>
![FTUI rollershutter page](https://github.com/repohub/fhem/raw/main/wiki_pictures/fhem_rollershutter_page.png)




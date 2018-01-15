# Welcome to Deep4L, a french DIY Robocars chapter

## Core Team

* Our mindmap (to make sure we did not forget anything):
https://coggle.it/diagram/Whvb3e2npwABt6Un

* Our Trello (to make sure all task are assigned):
https://trello.com/b/q523RpPF/diy-robocars-france-meetup-13-01-2018

* Our Meetup.com (to make sure it will be a success):
https://www.meetup.com/DIY-Robocars-France/

## Renault Digital Car
We have decided to start on the basis of the Donkey design for our first car:
* https://diyrobocars.com/110th-scale-rc-style-car/
* http://www.donkeycar.com/
* http://docs.donkeycar.com/

[[Alternative hardware]]

Original donkey repo has been cloned here :
* https://git.renault-digital.com/Deep4L/donkey

Main modifications :
- Support for Rx/TX with Web FPV
- Emergency Stop
- Some improvements

Arduino source code can be found here :
* https://git.renault-digital.com/Deep4L/arduino-pwm-proxy
You can use Arduino IDE to load the software to the Arduino controller.

Some additional scripts can be found here :
* https://git.renault-digital.com/Deep4L/tools
- wpa_supplicant.conf : example of file to use to connect to Winet and you own hotspot
- ip2slack.sh : a script for donkey to post its own IP address to a slack channel

Pi setup goodies :
* Enable ssh over bluetooth if wifi unavailable : 
  * https://hacks.mozilla.org/2017/02/headless-raspberry-pi-configuration-over-bluetooth/
* Wifi Password hash procedure :
  * http://carmalou.com/how-to/2017/08/16/how-to-generate-passcode-for-raspberry-pi.html
* Enable Pi Station + AP over Wifi (not actually recommended because of channel setting, preferring BT) :
  * http://imti.co/post/145442415333/raspberry-pi-3-wifi-station-ap

## External Links
* main DIY Robocars https://diyrobocars.com/
* Autonomous Racing Competition http://f1tenth.org/car-assembly


# Welcome to a french chapter of DIY Robocars

* Our Meetup.com (to make sure it will be a success):
https://www.meetup.com/DIY-Robocars-France/

We have decided to start on the basis of the Donkey design for our first car:
* https://diyrobocars.com/110th-scale-rc-style-car/
* http://www.donkeycar.com/
* http://docs.donkeycar.com/

[[Alternative hardware]]

Original donkey repo has been cloned here :
* https://github.com/robocars/donkey

Main modifications :
- Support for Rx/TX with Web FPV
- Emergency Stop
- Some improvements

Arduino source code can be found here :
* https://github.com/robocars/donkey-arduino
You can use Arduino IDE to load the software to the Arduino controller.

Some additional scripts can be found here :
* https://github.com/robocars/tools
- wpa_supplicant.conf : example of file to use to connect to various WiFi network
- ip2slack.sh : a script for donkey to post its own IP address to a slack channel
- and more

Pi setup goodies :
* Enable ssh over bluetooth if wifi unavailable : 
  * https://hacks.mozilla.org/2017/02/headless-raspberry-pi-configuration-over-bluetooth/
* Wifi Password hash procedure :
  * http://carmalou.com/how-to/2017/08/16/how-to-generate-passcode-for-raspberry-pi.html
* Enable Pi Station + AP over Wifi (not actually recommended because of channel setting, preferring BT) :
  * http://imti.co/post/145442415333/raspberry-pi-3-wifi-station-ap

Optimizations :
* [[Image enhancement]]
* [[Speed up model loading]]

## External Links
* main DIY Robocars https://diyrobocars.com/
* Autonomous Racing Competition http://f1tenth.org/car-assembly


# SBCs

| Board | RPi3B | Intel Joule 570x| NVidia Jetson TX1 | Dragonboard | Asus Thinkerboard, Banana Pi |
|-------|-------|-----------------|-------------------|-------------|--------------|
| CPU   | Broadcom BC2837 A53 4C| Atom T5700 4C |A57 4C | Qualcomm Snap 410C A53 4C | |
| Archi | 64bit RISC | 64bit x86 | 64bit RISC | 64bit RISC | |
| Speed | 1.2 | 1.7-2.4 | | 1.2 | |
| GPU | Broadcom Videocore IV | Intel HD | NVidia Maxel 256 CUDA Cores | Qualcomm Adreno 306 | |
| Mem | 1G DDR2 | 4G DDR4 | 4G DDR4 | 1G DDR3 | |
| OS  | Android, Linux, W10, IOT Core | Ubuntu, W10, IOT Core | Linux4Tegra (Ubuntu) | Android, Linux, W10, IOT Core | |
| Wifi+BT | A/G/N + Y | A/GN/AC + Y | AC + Y | B/G/N + Y | |
| GPIO V | 3.3V | 1.8V | 1.8V | 1.8V | |
| PWM | 2 | 4 | Y? | 0 | |
| USB | 4xA | 1A+1C | 1x3.0A+1x2.0A | 3A | |
| PCI-E | N | Y | Y | N | N |
| Camera | 1 MIPI-CSI | 2 MIPI-CSI | Y? | 1 MIPI-CSI | |
| Video encode | No | 4kx2kp60 | 4kx2kp30 | 1080p30 | |
| Power | 250-750m@5V | 130-600m@12V | ? (TK1 is 250-4800m@12V) | 50-400m@12V | |
| Cost | 50 EUR | 400 EUR+ | 550 EUR |
| Rem | | End of life | CUDA API, CUDA Deep Neural Network library | Quite equivalent to RPI3 | Not good enough |

## Outsiders
### The Parallela Board
Super fast, low power 18 cores coprocessor
https://www.parallella.org/board/
* 18-core credit card sized computer
* #1 in energy efficiency @ 5W
* 16-core Epiphany RISC SOC
* Zynq SOC (FPGA + ARM A9)
* Gigabit Ethernet 
* 1GB SDRAM
* Micro-SD storage
* Up to 48 GPIO pins
* HDMI, USB (optional)
* Open source design files
* Runs Linux
* 150 EUR

### Nano Pi M3
Cheap, 8 cores Raspberry Pi like but uncertain availability.
http://nanopi.io/nanopi-m3.html
* SoC： Samsung S5P6818 Octa-Core Cortex-A53, 400M Hz - 1.4G Hz
* Power Management Unit： AXP228 PMU, it supports software power-off and wake-up.
* System Memory： 1GB 32bit DDR3 RAM
* Storage： 1 x MicroSD Card Socket
* Ethernet： Gbit Ethernet(RTL8211E)
* WiFi： 802.11b/g/n
* Bluetooth： 4.0 dual mode
* Antenna： Porcelain Antenna IPX Interface
* Audio： 3.5 mm audio jack / via HDMI
* I2S: 7pin, 2.54mm pitch pin-header
* Microphone: onboard Microphone
* USB Host： 4 x USB 2.0 Host, two type A ports and two 2.54 mm pitch pin-headers
* MicroUSB: 1 x MicroUSB 2.0 Client, Type A
* LCD Interface： 0.5mm pitch 45 pin FPC seat, full color RGB 8-8-8
* HDMI: 1.4A Type A, 1080P
* LVDS: 20pin 2.00mm pitch pin-header
* DVP Camera： 0.5mm pitch 24 pin FPC seat
* GPIO： 2.54 mm pitch 40 pin-header
* Serial Debug Port： 2.54mm pitch 4pin-header
* User Key: K1 (power), Reset
* LED： 1 x power LED and 1 x status LED
* RTC Battery： RTC Battery Seat
* Heat Sink： 1 x Heat Sink with mounting holes
* Power： DC 5V/2A

### Android Smartphone
Hook an Arduino board on phone's usb controlled with Firmata protocol to achieve GPIO

Pros:
* Powerful and evolutive platform as the device can be easily replaced
* Wifi, BT, camera and battery on board
* AI tools available on Android

Cons:
* Smart devices might not be supported
* Not hardened

### Amazon DeepLens
https://aws.amazon.com/fr/deeplens/

MiniPC with Atom and camera, deep learning capabilities.

Cost : 250$ (only NA preorder for now)

# Smarts
## Movidius Neural Compute Stick: https://developer.movidius.com/
Add deep learning capabilities to SBCs by providing dedicated compute power

Requirements:
* x86_64 computer running Ubuntu 16.04 or 
* Raspberry Pi 3 Model B running Stretch desktop or 
* Ubuntu 16.04 VirtualBox instance, 
* USB 2.0 Type-A port (Recommend USB 3.0), 
* 1GB RAM, 
* 4GB free storage space

Cost : 100 EUR

## Google's AIY Vision Kit
https://aiyprojects.withgoogle.com/vision

# Lidar

[About](http://robohub.org/robots-101-lasers/)

| Brand | Link | Cost | Comment |
|-------|------|------|---------|
| Scanse Sweep V1 Scanning LIDAR | http://www.robotshop.com/eu/fr/scanner-laser-360-sweep-v1.html | 400 EUR | |
| RPLIDAR A2 | http://www.robotshop.com/eu/fr/scanner-laser-360-rplidar-a2.html | 450 EUR | Best price / perf rate ? |
| HOKUYO-UST-10LX-LASER | https://acroname.com/products/HOKUYO-UST-10LX-LASER?sku=R359-UST-10LX | 1700$ | Hi spec, require Ethernet connexion |

# Visu

| Brand | Resolution | Link | Cost | Comment |
|-------|------------|------|------|---------|
| ZED | 2k | https://www.stereolabs.com/ | 450 EUR | Depth detection |
| RPi Camera | 8mp / 1080p30 | https://www.raspberrypi.org/products/camera-module-v2/ | 30 EUR | |
| OpenMV M7 | 640x480p60 | https://openmv.io/collections/cams/products/openmv-cam-m7 | 70 EUR | On chip processing like line detection etc. |
| CMUCam5 Pixy | 1200x800 but actually using 640x480 ? | http://www.cmucam.org/projects/cmucam5 | 80 EUR | Learn and detect objects on chip, color pattern based |
| px4flow | 752x480 | https://pixhawk.org/modules/px4flow | 116 EUR | optical flow smart camera |
| Intel D400 | 1280x720 | https://software.intel.com/sites/default/files/Intel_RealSense_Depth_Cam_D400_Series_Datasheet.pdf | 150 EUR | Stereo camera |
 
# Distance sensors

| Sensor | FOV / dist | Cost ttc | Link |
|------- | ---------- | -------- | ---- |
| Teraranger Multiflex | 20/2 | 118 | http://www.teraranger.com/product/teraranger-multiflex/
| Teraranger One | 3/14 | 150 | http://www.teraranger.com/product/teraranger-one-distance-sensor-for-drones-and-robotics/
| Teraranger Evo | 2/60 | 150 | http://www.teraranger.com/product/teraranger-evo/




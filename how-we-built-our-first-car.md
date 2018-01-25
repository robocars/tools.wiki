# We started from :

* http://docs.donkeycar.com/

# 1.  Enable WiFi,

You need to add the wpa supplicant configuration to the path `/etc/wpa_supplicant/wpa_supplicant.conf`
(even better, you can add the wpa-supplicant.conf file in the root directory of the SD Card , just after having flashed the donkey reference image) 

```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=FR

# Example for a simple WiFi hotspot (samsung tablet here)
network={
        ssid="<tabled ssid>"
        priority=1
        psk="<wifi password>"
}

# Second example for a simple WiFi hotspot (apple iPhone 7s here)
network={
        ssid="<iPhone 7s SSID>"
        priority=2
        psk="<wifi password>"
        key_mgmt=WPA-PSK
}

# Example for a complex corporate network (WPA-PEAP auth)
network={
        ssid="WINET"
        proto=RSN
        priority=1
        key_mgmt=WPA-EAP
        pairwise=CCMP
        auth_alg=OPEN
        eap=PEAP
        identity="< ipn >"
        password="< password >"
        phase1="peaplabel=0"
        phase2="auth=MSCHAPV2"
}
```
Check https://git.renault-digital.com/Deep4L/tools for a sample of wpa-supplicant.conf

# 2.  Be sure the whole SD Card is allocated to the partition (Lot of pictures will be recorded on it)

``` bash
sudo raspi-config
```

Select `Advanced Options`
``` 
┌─────────┤ Raspberry Pi Software Configuration Tool (raspi-config) ├──────────┐
│                                                                              │
│    1 Change User Password           Change password for the default u        │
│    2 Hostname                       Set the visible name for this Pi         │
│    3 Boot Options                   Configure options for start-up           │
│    4 Localisation Options           Set up language and regional sett        │
│    5 Interfacing Options            Configure connections to peripher        │
│    6 Overclock                      Configure overclocking for your P        │
│    7 Advanced Options               Configure advanced settings              │
│    8 Update                         Update this tool to the latest ve        │
│    9 About raspi-config             Information about this configurat        │
│                                                                              │
│                                                                              │
│                                                                              │
│                     <Select>                     <Finish>                    │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

Then `Expand filesystem`

``` 
┌─────────┤ Raspberry Pi Software Configuration Tool (raspi-config) ├──────────┐
│                                                                              │
│    A1 Expand Filesystem             Ensures that all of the SD card s        │
│    A2 Overscan                      You may need to configure oversca        │
│    A3 Memory Split                  Change the amount of memory made         │
│    A4 Audio                         Force audio out through HDMI or 3        │
│    A5 Resolution                    Set a specific screen resolution         │
│    A6 GL Driver                     Enable/Disable experimental deskt        │
│                                                                              │
│                                                                              │
│                                                                              │
│                                                                              │
│                                                                              │
│                                                                              │
│                     <Select>                     <Back>                      │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

Reboot the raspberry card to complete partition resizing.
```bash
sudo reboot
```
# 3. Add missing pyserial python package:
```
pip install pyserial
```
# 4. Free com port

By default, pi com port is allocated as a console port, preventing our App to use it.
To free the com port :
```
sudo systemctl stop serial-getty@ttyS0.service
sudo systemctl disable serial-getty@ttyS0.service
```

Then, change the /boot/cmdline.txt :
- remove the line: console=serial0,115200
- add enable_uart=1

```
sudo nano /boot/cmdline.txt
```

``` bash
sudo raspi-config
```

Select `Interfacing Options`:
```
┌─────────┤ Raspberry Pi Software Configuration Tool (raspi-config) ├──────────┐
│                                                                              │
│    1 Change User Password           Change password for the default u        │
│    2 Hostname                       Set the visible name for this Pi         │
│    3 Boot Options                   Configure options for start-up           │
│    4 Localisation Options           Set up language and regional sett        │
│    5 Interfacing Options            Configure connections to peripher        │
│    6 Overclock                      Configure overclocking for your P        │
│    7 Advanced Options               Configure advanced settings              │
│    8 Update                         Update this tool to the latest ve        │
│    9 About raspi-config             Information about this configurat        │
│                                                                              │
│                                                                              │
│                                                                              │
│                     <Select>                     <Finish>                    │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

Select `P6 Serial`:
```
┌─────────┤ Raspberry Pi Software Configuration Tool (raspi-config) ├──────────┐
│                                                                              │
│    P1 Camera                        Enable/Disable connection to the         │
│    P2 SSH                           Enable/Disable remote command lin        │
│    P3 VNC                           Enable/Disable graphical remote a        │
│    P4 SPI                           Enable/Disable automatic loading         │
│    P5 I2C                           Enable/Disable automatic loading         │
│    P6 Serial                        Enable/Disable shell and kernel m        │
│    P7 1-Wire                        Enable/Disable one-wire interface        │
│    P8 Remote GPIO                   Enable/Disable remote access to G        │
│                                                                              │
│                                                                              │
│                                                                              │
│                                                                              │
│                     <Select>                     <Back>                      │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

To the question `Would you like a login shell to be accessible over serial?`, answer `No`

To the question `Would you like the serial port hardware to be enabled?`, answer `Yes`

# 5 Use a ramdisk to store records
Recording images and json files directly on SD Card could create real time issue on rpi patform (io wait) since SD Card performance are very poor on small files. An alternative is to store records in a ramdisk.

To create a ramdisk (tmpfs) partition, edit `/etc/fstab`, and add :

```
tmpfs /tmpfs tmpfs defaults,noatime,nosuid,size=500m 0 0
``` 

Reboot your rpi.

Now, in your donkey directory (d2 or wherever you created your car directory with createcar script), remove data directory and add sym link to tmpfs :
```
rm -r -f data
ln -s /tmpfs data
```

Now, your images and json are recorded in RAM.
Warning : it means that as soon as you reboot/switch off your raspberry, everything is lost !!! Backup your data to the sdcard (or elsewhere) after each run.

# how to intercept/reinject PWM orders with Arduino (useful to run the car for learning with original remote control)

https://github.com/openmv/openmv-projects/blob/master/donkey-car/servo_controller/servo_controller.ino

# PCA9685 datasheet :
https://www.adafruit.com/product/815
https://cdn-shop.adafruit.com/datasheets/PCA9685.pdf

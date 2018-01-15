# PWM Chain

```
Transmitter <--- 2.4 GHz ---> Receiver <--- PWM Signal Ch 0---> Arduino <--- Seria Link ---> Raspberry/Donkey <--- I2C ---> PCA9685 Hat <--- PWM Ch0---> Steering Servo
                                       <--- PWM Signal Ch 1--->                                                                         <--- PWM Ch1---> ESC Throttle
```
From Receiver :

PWM are 60 Hz (16.666 ms period) square output signal with variable pulse width :
  - idle position (mid) : pulse width is 1500us
  - Position low : pulse width is 1000us
  - Position high : pulse width is 2000us

Donkey internals manage throttle and steering as a floating value between -1 and +1

[txcontroller.py](https://github.com/robocars/donkey/blob/RD/donkeycar/parts/txcontroller.py) then map pulse range to -1/+1, this is the purpose of local map_range function.
Those are theoretical values, you have to calibrate it.
txcontroller calibration is based on following constants (which can be found in deployed config.py file):
TX_THROTTLE_MIN = 913
TX_THROTTLE_MAX = 2111
TX_STEERING_MIN = 960
TX_STEERING_MAX = 2060


When driving itself, donkey convert back -1/+1 throttle and steering value to PWM signal through PCA9685 daughter board.
This is done in [actuator.py](https://github.com/robocars/donkey/blob/RD/donkeycar/parts/actuator.py)

PCA9685 expect to have a ration and not an absolute pulse width. Ration is base 4095 for 60Hz clock (16.666ms period)
It means that for :
-for idle (mid) position, we need 1500us pulse size :  (1500/16666)*4095 = 369
-for low position, we need 1000us pulse size : (1000/16666)*4095 = 246
-for high position, we need 2000us pulse size : (2000/16666)*4095 = 491
Conversion is done by dk.utils.map_range function

Those are theoretical values, you have to calibrate it.
actuator calibration is based on following constants (which can be found in deployed config.py file):

THROTTLE_FORWARD_PWM = 410
THROTTLE_STOPPED_PWM = 384
THROTTLE_REVERSE_PWM = 310
STEERING_AMPLITUDE = 100
STEERING_LEFT_PWM = 369+STEERING_AMPLITUDE
STEERING_RIGHT_PWM = 369-STEERING_AMPLITUDE

Note : reverse direction is not really implemented.

# Serial port : usage and perf issue

By default, on Raspberry pi3, hardware full feature uart is dedicated to Bluetooth controller.
The second uart (called mini uart) is by default allocated to console.

In [how-we-built-our-first-car], we described how to gain access to mini uart.

However, we noticed real time issue on this uart (some freeze).
To improve performance, we suggest to switch to hardware UART (until you don't need onboard bluetooth).

First, edit /boot/config.txt and add at the end :
```
# disable Bluetooth and swap UART
dtoverlay=pi3-disable-bt
dtoverlay=pi3-miniuart-bt
```

Then to disable the systemd service that initialises the modem so it doesn't use the UART, use the following command :

```
sudo systemctl disable hciuart
``` 

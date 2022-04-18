Connect ST-Link GND to ESC main GND pad (negative battery terminal) and power ESC via battery pads to flash.

Connect ST-Link SWD/SWCLK to the following pads in turn and flash each ESC on the 4in1:

A = SWD motor4
B = SWC motor4

C= SWD motor2
D= SWC motor2

E = SWC motor3
F = SWD motor3

H = SWD motor1
I = SWC motor1

![image](https://user-images.githubusercontent.com/7933842/163869943-f8d1a6a9-8f77-4aec-966b-0401a8f1819a.png)

Overall flashing process is as described in https://github.com/AlkaMotors/AM32-MultiRotor-ESC-firmware/wiki/Crawler-AM32--single-ESC-Flashing-Tutorial#step-6-stm32cubeprogrammer

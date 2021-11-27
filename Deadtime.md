# Deadtime
**Can you add a description of what deadtime is here please**

Deadtime in AM32 is expressed in units of 20.8 ns, just like in BLHeli_S. Therefore, a deadtime setting of 40 units is equivalent to a deadtime of 832 ns. See https://github.com/AlkaMotors/AM32-MultiRotor-ESC-firmware/blob/master/Inc/targets.h for target specific values. 

Deadtime can not be changed in the configurator, but by defining it for the target ESC and recompiling only.

### Reason for this scaling
Since many AM32 users come from BLHeli_S (and similar firmwares running on the EFM8), deadtime in AM32 is expressed in the same way. BLHeli_S runs on the EFM8BB2 at 48 MHz. On that platform, one clock cycle is 20.8 ns long, and that's the time a timer (without prescaling) needs to count up by 1. Deadtime is generated with such a timer.
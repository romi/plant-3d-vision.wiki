We here list the hardware and firmware configurations for the diffent scanner build by the ROMI partners.

## Lyon-1 (Production)

### Hardware:

#### Aluminium frame
40x40 B-type frame.

#### X-Carve
Upside-down mount of the CNC on the aluminium frame.

### Firmware

29/03/2019: Grbl 1.0c
```
$0=10 (step pulse, usec)
$1=255 (step idle delay, msec)
$2=0 (step port invert mask:00000000)
$3=4 (dir port invert mask:00000100)
$4=0 (step enable invert, bool)
$5=0 (limit pins invert, bool)
$6=0 (probe pin invert, bool)
$10=3 (status report mask:00000011)
$11=0.020 (junction deviation, mm)
$12=0.002 (arc tolerance, mm)
$13=0 (report inches, bool)
$20=0 (soft limits, bool)
$21=0 (hard limits, bool)
$22=1 (homing cycle, bool)
$23=3 (homing dir invert mask:00000011)
$24=25.000 (homing feed, mm/min)
$25=750.000 (homing seek, mm/min)
$26=250 (homing debounce, msec)
$27=1.000 (homing pull-off, mm)
$30=12000. (rpm max)
$31=0. (rpm min)
$100=40.000 (x, step/mm)
$101=40.000 (y, step/mm)
$102=188.976 (z, step/mm)
$110=8000.000 (x max rate, mm/min)
$111=8000.000 (y max rate, mm/min)
$112=500.000 (z max rate, mm/min)
$120=500.000 (x accel, mm/sec^2)
$121=500.000 (y accel, mm/sec^2)
$122=50.000 (z accel, mm/sec^2)
$130=790.000 (x max travel, mm)
$131=790.000 (y max travel, mm)
$132=100.000 (z max travel, mm)
```

## Lyon-2 (Development)

### Hardware:

#### Aluminium frame
30x30 B-type frame. Re-inforced with large wood corners to stiffen the structure.

#### X-Carve
Regular (not upside-down as in Lyon-1) mount of the CNC on the aluminium frame.

### Firmware
We upgraded the Grbl firmware to v1.1f to benefit from the changes and upgrades with the new firmware.

We applied the following modifications:
1. Set travel limits:
    - `$20=1`, to activate the "soft limits", _ie_. to respect `Max Travel` in X, Y & Z;
    - `$130=780`, to limit the X-axis travel to 780mm;
    - `$131=790`, to limit the Y-axis travel to 790mm;
    - `$132=150`, to limit the Z-axis travel to 150mm;
2. Activate homing cycle:
    - `$22=1`, to enable homing, _ie_. allow to find a consistent initial position; 
3. Set movement directions, use the [mask table](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Configuration#2--step-port-invert-mask) to select the right value:
    - `$3=0`, axis directions;
    - `$23=3`, homing direction;
4. Set maximum speed (mm/min):
    - `$25=5000`, initial homing speed, _ie_. speed when performing the first "search" for origin limit switches;
    - `$110=8000`, max speed of the X-axis;
    - `$111=8000`, max speed of the Y-axis;
    - `$112=1000`, max speed of the Z-axis;
5. Set acceleration values (mm/s^2):
    - `$120=100`, acceleration for X-axis; 
    - `$121=100`, acceleration for Y-axis; 
    - `$122=50`, acceleration for Z-axis; 

Here is the full setting list as returned by the `$$` command when connected to Grbl (29/03/2019):
```
Grbl 1.1f ['$' for help]
[MSG:'$H'|'$X' to unlock]
ok
$0=10
$1=255
$2=0
$3=6
$4=0
$5=0
$6=0
$10=3
$11=0.020
$12=0.002
$13=0
$20=0
$21=0
$22=1
$23=3
$24=25.000
$25=750.000
$26=250
$27=1.000
$30=12000
$31=0
$32=0
$100=40.000
$101=40.000
$102=188.947
$110=8000.000
$111=8000.000
$112=500.000
$120=500.000
$121=500.000
$122=50.000
$130=790.000
$131=790.000
$132=150.000
```
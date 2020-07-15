# Connecting to arduino
First you need to find  which USB port your arduino is connect to. 
To do so, you can use ``dmesg -w``:
1. make sure the usb cable from the arduino is unplugged
2. run ``dmesg -w`` in a terminal
3. connect the usb and see something like:
```bash
[70480.940181] usb 1-2: new full-speed USB device number 31 using xhci_hcd
[70481.090857] usb 1-2: New USB device found, idVendor=2a03, idProduct=0043, bcdDevice= 0.01
[70481.090862] usb 1-2: New USB device strings: Mfr=1, Product=2, SerialNumber=220
[70481.090865] usb 1-2: Product: Arduino Uno
[70481.090868] usb 1-2: Manufacturer: Arduino Srl            
[70481.090871] usb 1-2: SerialNumber: 554313131383512001F0
[70481.093408] cdc_acm 1-2:1.0: ttyACM0: USB ACM device
```
The important info here is ``ttyACM0``!

Then you can use [picocom](https://github.com/npat-efault/picocom) to connect to the arduino:
```bash
picocom /dev/ttyACM0 -b 115200
```

Note: `-b 115200` is the baudrate of the connection, read the [picocom man page](https://linux.die.net/man/8/picocom) for more info.

Once connected you should see something like:
```bash
picocom v2.2

port is        : /dev/ttyACM0
flowcontrol    : none
baudrate is    : 115200
parity is      : none
databits are   : 8
stopbits are   : 1
escape is      : C-a
local echo is  : no
noinit is      : no
noreset is     : no
nolock is      : no
send_cmd is    : sz -vv
receive_cmd is : rz -vv -E
imap is        : 
omap is        : 
emap is        : crcrlf,delbs,

Type [C-a] [C-h] to see available commands

Terminal ready

Grbl 1.1f ['$' for help]
[MSG:'$H'|'$X' to unlock]
```

**Troubleshooting:**

If you get an error about permission access:
Check in what group you are with:
```bash
groups ${USER}
```
If you are not in `dialout`:
```bash
sudo gpasswd --add ${USER} dialout
```
Then log out and back in to see changes!

# Using Grbl:

## Getting help

You can type `$` (and press enter) to get help.
You should not see any local echo of the `$` and enter. Grbl should respond with:
```
[HLP:$$ $# $G $I $N $x=val $Nx=line $J=line $SLP $C $X $H ~ ! ? ctrl-x]
ok
```

## Accessing the saved configuration

To access the saved configuration, type `$$` to obtain the parameter values. For example our config is:
```
$0=10
$1=255
$2=0
$3=5
$4=0
$5=0
$6=0
$10=1
$11=0.020
$12=0.002
$13=0
$20=1
$21=0
$22=1
$23=0
$24=25.000
$25=5000.000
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
$112=1000.000
$120=100.000
$121=100.000
$122=50.000
$130=780.000
$131=790.000
$132=150.000
```

## Homing the X-carve

Once you are sure that everything is connected properly (especially the limit switches) you can try to "home" the X-Carve manually using `$H` in the previous terminal connected to Grbl.

**WARNING:** be ready to use the emergency stop button in case the axes move in the opposite direction of your limit switches!
In such case, see [grbl configuration](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Configuration) man page to edit the 
direction port (change the value of `$3`).

Notes: If you don't see anything when you type the commands, its perfectly normal!

## Change homing direction:

This setting inverts the direction signal for each axis. By default, Grbl assumes that the axes move in a positive direction when the direction pin signal is low, and a negative direction when the pin is high. Often, axes don't move this way with some machines. This setting will invert the direction pin signal for those axes that move the opposite way.

This invert mask setting works exactly like the step port invert mask and stores which axes to invert as bit flags. To configure this setting, you simply need to send the value for the axes you want to invert. Use the table above. For example, if want to invert the Y axis direction only, you'd send `$3=2` to Grbl and the setting should now read `$3=2 (dir port invert mask:00000010)`

| Setting Value | Mask |Invert X | Invert Y | Invert Z |
|:-------------:|:----:|:-------:|:--------:|:--------:|
| 0 | 00000000 |N | N | N |
| 1 | 00000001 |Y | N | N |
| 2 | 00000010 |N | Y | N |
| 3 | 00000011 |Y | Y | N |
| 4 | 00000100 |N | N | Y |
| 5 | 00000101 |Y | N | Y |
| 6 | 00000110 |N | Y | Y |
| 7 | 00000111 |Y | Y | Y |

## Edit the acceleration rates values `$120`, `$121` & `$123`

This sets the axes acceleration parameters in mm/second/second. Simplistically, a lower value makes Grbl ease slower into motion, while a higher value yields tighter moves and reaches the desired feed rates much quicker. Much like the max rate setting, each axis has its own acceleration value and are independent of each other. This means that a multi-axis motion will only accelerate as quickly as the lowest contributing axis can.

Again, like the max rate setting, the simplest way to determine the values for this setting is to individually test each axis with slowly increasing values until the motor stalls. Then finalize your acceleration setting with a value 10-20% below this absolute max value. This should account for wear, friction, and mass inertia. We highly recommend that you dry test some G-code programs with your new settings before committing to them. Sometimes the loading on your machine is different when moving in all axes together.

For example you can send `$120=100.0` to set the X axis acceleration rate to 100 mm/second².
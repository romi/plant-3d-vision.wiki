## Connect the hardware to the controller

### Finding the USB port
To identify the USB port used to pilot the CNC & the gimbal follow this procedure:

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


### Defines USB port controlling the CNC
Follow the [finding the USB port](finding-the-usb-port) using the USB cable attached to the Arduino.
Then edit the `Scan.scanner.cnc_args` section of the TOML configuration file from `romiscanner/config/hardware_scan.toml` with the correct USB port value:
```toml
[Scan.scanner.cnc] # These are kwargs passed to the CNC constructor
port = "/dev/ttyACM0"
```

### Defines USB port controlling the Gimbal
Follow the [finding the USB port](finding-the-usb-port) using the USB cable attached to the Arduino.
Edit the `Scan.scanner.gimbal_args` section of the TOML configuration file from `romiscanner/config/hardware_scan.toml` with the correct USB port value:
```toml
[Scan.scanner.gimbal]
port = "/dev/ttyACM1"
```


## Setup a database
If you don't have a database yet, you have to initialize one, *e.g.* in the `~/ROMI/DB` path:
```
export ROMI_DB=~/ROMI/DB
mkdir -p $ROMI_DB
cd $ROMI_DB
touch romidb
```


## Connect to the rovercam network
If you use the wPiZero to take pictures, use your wifi to connect to the `rovercam` network.


## Start a scan task
Once the setup is OK, you can launch a `Scan` task with:
```bash
romi_run_task Scan $ROMI_DB/myscan_001 --config romiscanner/config/hardware_scan.toml
```

This will create a scan `myscan_001` in the DB!
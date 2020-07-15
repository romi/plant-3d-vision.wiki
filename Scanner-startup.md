## Get the arduino ready

### Finding the right port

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

Edit the `Scan.scanner.cnc_args` section of the TOML configuration file from `romiscanner/config/hardware_scan.toml` to read:
```toml
[Scan.scanner.cnc_args] # These are kwargs passed to the CNC constructor
homing = true
port = "/dev/ttyACM0"
```

# Usb over IP from raspberry

## Server
* `apt-get install linux-tools-generic` (Depending on what you run it on)
* `modprobe usbip_host`
* `sudo echo 'usbip_host' >> /etc/modules`

### To list usb devices and get busid
`usbip list -l`
 - busid 1-1.1 (0424:ec00)
   Standard Microsystems Corp. : SMSC9512/9514 Fast Ethernet Adapter (0424:ec00)
 - busid 1-1.2 (0781:5583)
   SanDisk Corp. : unknown product (0781:5583)
 - busid 1-1.3 (0463:ffff)
   MGE UPS Systems : UPS (0463:ffff)
 - busid 1-1.4 (0658:0200)
   Sigma Designs, Inc. : unknown product (0658:0200)
 - busid 1-1.5 (0403:6001)
   Future Technology Devices International, Ltd : FT232 USB-Serial (UART) IC (0403:6001)

* `sudo usbipd -D`
* `sudo usbip bind -b 1-1.3`
* `sudo usbip bind -b 1-1.4`
* `sudo usbip bind -b 1-1.5`

***

## Client
* `apt-get install linux-tools-generic`
* `modprobe vhci-hcd`
* `echo 'vhci-hcd' >> /etc/modules`

* `usbip list -r $remote_host`
* `usbip attach -r $remote_host -b 1-1.3`
* `usbip attach -r $remote_host -b 1-1.4`
* `usbip attach -r $remote_host -b 1-1.5`

Another take at it:
https://3mdeb.com/os-dev/linux-rpi-and-usb-over-ip-updated/
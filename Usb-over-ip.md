2020-11-15 Now followed this guide: https://derushadigital.com/other%20projects/2019/02/19/RPi-USBIP-ZWave.html

_# Usb over IP from raspberry_

_## Server (Raspberry Pi3)_
_* `apt-get install usbip`_
_* `modprobe usbip_host`_
_* `sudo echo 'usbip_host' >> /etc/modules`_

_### To list usb devices and get busid_
_`usbip list -l`_
 _- busid 1-1.1 (0424:ec00)_
   _Standard Microsystems Corp. : SMSC9512/9514 Fast Ethernet Adapter (0424:ec00)_
 _- busid 1-1.2 (0781:5583)_
   _SanDisk Corp. : unknown product (0781:5583)_
 _- busid 1-1.3 (0463:ffff)_
   _MGE UPS Systems : UPS (0463:ffff)_
 _- busid 1-1.4 (0658:0200)_
   _Sigma Designs, Inc. : unknown product (0658:0200)_
 _- busid 1-1.5 (0403:6001)_
   _Future Technology Devices International, Ltd : FT232 USB-Serial (UART) IC (0403:6001)_

_* `sudo usbipd -D`_
_* `sudo usbip bind -b 1-1.3`_
_* `sudo usbip bind -b 1-1.4`_
_* `sudo usbip bind -b 1-1.5`_

_***_

_## Client (Ubuntu)_
_* `sudo apt-get install linux-tools-generic`_
_* `sudo apt install linux-tools-common`_
_* `sudo modprobe vhci-hcd`_
_* `echo 'vhci-hcd' >> /etc/modules`_

_* `usbip list -r $remote_host`_
_* `usbip attach -r $remote_host -b 1-1.3`_
_* `usbip attach -r $remote_host -b 1-1.4`_
_* `usbip attach -r $remote_host -b 1-1.5`_

Another take at it...
https://community.home-assistant.io/t/rpi-as-z-wave-zigbee-over-ip-server-for-hass/23006

Or use ser2net and socat...
https://community.openhab.org/t/share-z-wave-dongle-over-ip-usb-over-ip-using-ser2net-socat-guide/34895
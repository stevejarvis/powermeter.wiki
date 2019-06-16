BLE
===
Created Saturday 29 December 2018

Protocol for characteristics specified at the bluetooth.com site.

Attached here, too: [org.bluetooth.characteristic.cycling_power_measurement.xml](uploads/9c364330ea5ec8a9bae8da0c881ad12e/org.bluetooth.characteristic.cycling_power_measurement.xml) 


Overall power profile (also receiver/agent): [CPP_v1.1.pdf](uploads/aa7f75d07810625f13199b7354b832e4/CPP_v1.1.pdf) 
Power service: [CPS_v1.1.pdf](uploads/8726b92594a283ebb2f2ce039d5493de/CPS_v1.1.pdf)

Overview
--------
Basically, the power service requires 3 characteristics:

 * Power Measurement Char:     0x2A63
 * Cycling Power Feature Char: 0x2A65
 * Sensor Location Char:       0x2A5D

Chrome BLE
----------

Chrome can do BLE: https://developers.google.com/web/updates/2015/07/interact-with-ble-devices-on-the-web

DFRobot Bluno Beetle Characteristic
-----------------------------------

### Service Info

Primary Service
	/org/bluez/hci0/dev_78_04_73_05_59_14/service0023
	0000dfb0-0000-1000-8000-00805f9b34fb
	Unknown
Characteristic
	/org/bluez/hci0/dev_78_04_73_05_59_14/service0023/char0024
	0000dfb1-0000-1000-8000-00805f9b34fb
	Unknown
Descriptor
	/org/bluez/hci0/dev_78_04_73_05_59_14/service0023/char0024/desc0026
	00002901-0000-1000-8000-00805f9b34fb
	Characteristic User Description
Characteristic
	/org/bluez/hci0/dev_78_04_73_05_59_14/service0023/char0027
	0000dfb2-0000-1000-8000-00805f9b34fb
	Unknown
Descriptor
	/org/bluez/hci0/dev_78_04_73_05_59_14/service0023/char0027/desc0029
	00002901-0000-1000-8000-00805f9b34fb
	Characteristic User Description


### Change Noti

[CHG] Attribute /org/bluez/hci0/dev_78_04_73_05_59_14/service0023/char0024 Value:
  63 39 30 2e 30 30 0d 0a 70 33 2e 33 36 0d 0a 70  c90.00..p3.36..p
  33 2e 33 36                                      3.36
 

Feather Version
---------------
This lib: https://github.com/adafruit/Adafruit_BluefruitLE_nRF51
Or... I shoulda got the nRF52 chip: https://github.com/adafruit/Adafruit_nRF52_Arduino
https://learn.adafruit.com/bluefruit-nrf52-feather-learning-guide/custom-hrm[CPP_v1.1.pdf](uploads/74a63a37ecbb1ff2e9001c7f2c41a371/CPP_v1.1.pdf)
I had to unpair and re-pair the BT003 like twice before it worked right.. 

sudo bluetoothctl

use "help" if you want more details about the available commands. The first time, you'll have to run the following:

power on

agent on

scan on

wait for the device to be discovered, note it's address (you can then use tab for auto-completion)

[NEW] Device 0C:FC:83:17:0D:B5 BT003

[bluetooth]# pair 0C:FC:83:17:0D:B5

Attempting to pair with 0C:FC:83:17:0D:B5

[CHG] Device 0C:FC:83:17:0D:B5 Connected: yes

[CHG] Device 0C:FC:83:17:0D:B5 Modalias: usb:v0000p0000d0000

[CHG] Device 0C:FC:83:17:0D:B5 UUIDs: 00001124-0000-1000-8000-00805f9b34fb

[CHG] Device 0C:FC:83:17:0D:B5 UUIDs: 00001200-0000-1000-8000-00805f9b34fb

[CHG] Device 0C:FC:83:17:0D:B5 ServicesResolved: yes

[CHG] Device 0C:FC:83:17:0D:B5 Paired: yes

Pairing successful

[CHG] Device 0C:FC:83:17:0D:B5 ServicesResolved: no

[CHG] Device 0C:FC:83:17:0D:B5 Connected: no

[CHG] Device C1:EE:7E:EA:11:AC RSSI: -85

[CHG] Device C7:1B:0D:D6:A7:3D RSSI: -74

[bluetooth]# trust  0C:FC:83:17:0D:B5

[CHG] Device 0C:FC:83:17:0D:B5 Trusted: yes

Changing 0C:FC:83:17:0D:B5 trust succeeded

[CHG] Device C1:EE:7E:EA:11:AC RSSI: -66

[bluetooth]# connect  0C:FC:83:17:0D:B5

Attempting to connect to 0C:FC:83:17:0D:B5

[CHG] Device 0C:FC:83:17:0D:B5 Connected: yes

Connection successful

[BT003]# quit
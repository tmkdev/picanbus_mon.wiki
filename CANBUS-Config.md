Couple of things..

Set up a virtual vcan interface if you want to test things. You can replay raw canbus logs into vcan0 and set hs_disp.py to read from it. 

(As root/sudo)
add vcan to /etc/modules to load vcan modules. 

Copy scripts/vcan0 to -> /etc/network/interfaces.d/

Set up can0 (Canable with candlelight firmware)
Copy scripts/can0 -> /etc/network/interfaces./

Reboot and both should be available. 


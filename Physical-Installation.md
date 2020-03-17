## Hardware Used:
* Raspberry Pi 3 (I have tested the install script on a Pi Zero too. Seems to be OK. Pi 4 would be better!) 
* SD card. Probably 8GB or more. 
* iUniker Raspberry Pi 3 B+ Case
* [Canable](https://canable.io/) running [Candlelight Firmware](https://github.com/candle-usb/candleLight_fw)
* DS3231 RTC (Totally Optional)
* Various HDMI and USB cables
* USB Car Charger capable of 2.4A 
* Cadillac CTS Navtool for HDMI->OEM Screen integration and Android Auto
* Bluetooth Media Control (Round $5 one from China) [Bi X7V7](https://www.ebay.com/itm/Bluetooth-Media-Audio-Music-Remote-Control-Button-Car-Steering-Wheel-New-Bi-X7V7/303477766346?hash=item46a8af38ca:m:mqu0NUNnU0rlMYXlvVdEbFg)

## Car Mods
I ended up installing this thing in my center console. I bought a wrecked one from ebay so that I could cut up and hack on one without disassembling the car. For the Caddy CTS Gen2 you only need the cubby part. You just can't buy one anymore. I ended up installing a panel mount HDMI coupler and panel mount microusb coupler for Canable->CAN interface. 

I used the screw mounts on the back of pi case and a 2.5mm bolt on top to pin the case to the side of the center console cubbie. The bottom I used a screw as a stud. There was not enough clearance to use to heads to slot the pi in. It's still REALLY stable and solid. And I can easily remove the pi. Cable as needed - USB->Microusb->Canable. HDMI->HDMI->Navtool. USB->Navtool. USB Charger->USB switch->Pi. YOU MUST HAVE A SWITCH OR LIKE DEAD BATTERIES. Switched power in these cars is hard to find. Besides - I don't think I need this running all the time!?

HDMI was run back to the navtool behind the radio. The canable sits just outside the cubbie at the end of the microusb panel mount. I cut up a OBD cable from a a cheap Chinese OBD monitor I had and just connected CANH and CANL to the canable. Run it under the dash and up the console. 

![CutTemplate](../raw/master/screenshots/CutTemplate.jpg)
![CutHole](../raw/master/screenshots/CutHole.jpg)
![PanelConnectors](../raw/master/screenshots/PanelConnectors.jpg)
![USBInside](../raw/master/screenshots/USBInside.jpg)
![Installed](../raw/master/screenshots/PlugInTest_AllInstalled.jpg)


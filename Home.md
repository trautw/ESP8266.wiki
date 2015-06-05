# Welcome to the Christoph Trautwein ESP8266 wiki!

![2 digital output, 4 digital input, 1 analog input, 1 analog output](https://github.com/trautw/ESP8266/blob/master/2015-06-04%2021.58.15.jpg)
1 analog input (poti), 4 digital inputs (dip switch), 2 digital outputs (led), 1 analog output (servo)

## Level 0: Getting interested in ESP8266

Ok, you already mastered this level. Otherwise you would not read this page.

## Level 1: Buying a ESP8266

First you have to decide **which model** you want. The different packages are named like "ESP-NN". 
* The ESP-01 has only quite a limited number of pins but it is the cheapest and can be easily connected because it uses the 2.54mm raster.
* The ESP-07 has lots of outputs, has a connector for an external antenna and is equipped with an internal ceramic antenna. It const a few cents more than ESP-01 and comes with a 2mm raster. This is my favorite model. There are adapters for 2.54mm

Next choose your source. You can buy from
* ebay: Search for ESP-07 and have a close look where it comes from
* aliexpress: Search for ESP-07 and expect to get it in your hand 6 weeks later

To flash your ESP8266 you probably need a USB to serial converter. Another benefit of such a device is that it generates the 3.3V you need as power supply. I tried different models. The one that works looks like this:
http://www.ebay.de/itm/USB-to-RS232-Serial-TTL-PL2303-USB-UART-Board-PL-2303HX-Module-Konverter-Arduino-/111536128506?pt=LH_DefaultDomain_77&hash=item19f81241fa

## Level 2: Flashing

The ESP8266 comes with software that makes a wifi modem using AT style commands. It is much easier to use by using the lua language. To make this possible you have to flash another firmware.
* Download flasher:
    git clone https://github.com/nodemcu/nodemcu-flasher.git
Start ESP8266Flasher.exe in Win64/Release
Connect
* Serial GND --> ESP8266 GND
* Serial 3.3V --> ESP8266 VCC
* Serial TXD --> ESP8266 RXD
* Serial RXD --> ESP8266 TXD
* ESP8266 CH_PD --> VCC
* ESP8266 GPIO15 --> GND
* ESP8266 GPIO0 --> GND (for programming)

Connect and Flash

## Level 3: Connect IDE

Disconnect ESP8266 GPIO0
Download IDE
    git clone https://github.com/4refr0nt/ESPlorer.git
Start ESPlorer.jar
Select the COM device and 9600

## Level 4: Upload LUA Files
Update the file webserver/constants.lua according to your Wifi and Hardware configuration.
Upload the files in webserver/

Study: https://github.com/nodemcu/nodemcu-firmware/wiki/nodemcu_api_en

## Level 5: Hardware
* The LEDs should be connected to +5V current limited by a 560R
* The Servo needs 5V as well

## Level 6: tba
Something with JSON

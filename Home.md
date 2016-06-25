Welcome to the LimboCitizen wiki!

LimboCitizen is an Interactive Video installation. The user can navigate through multiple rooms. The story unfolds when the user scans strategically placed rfid readers.

## Hardware:
- A main laptop running Nodejs
- Multiple Raspberry pi's running Debian Jesse. Each connected to 1 headphone connected via bluetooth.
- ESP8266 connected to rfid readers.
- One dedicated router to run an small private WIFI network.
- arduino connected to one of the Raspberry pi's to control 220V power outlets with relays.

## Code:
Most of the code is written in Nodejs and Arduino

## How it works
The RFID readers connected to the ESP modules are listeniing for scans. Once the User scans One of the readers it will send a package containing 5 bytes via UDP. The Laptop is listening for these packages on the same UDP port. When a package comes in it will figure out what needs to happen.
 
This project consists of multiple components.

1. laptop.js
2. raspberrypi.js
3. videoservice.js
4. lightservice.js

Welcome to the LimboCitizen wiki!

LimboCitizen is an Interactive Video installation. Users can navigate through multiple rooms. The story unfolds as the user scans strategically placed RFID readers. 

## Hardware:
- ESP8266 connected to RFID readers.
- A main laptop (could also be a raspberry pi) running Nodejs
- Multiple Raspberry pi's running Nodejs. Each connected to their own headphone via bluetooth.
- One dedicated router to run an small private WIFI network.
- Arduino controlling relays to switch 220V power outlets. (Connected to a raspberry pi to handle the communication)

## Code:
Most of the code is written in Nodejs and Arduino

## How it works
All the components are connected through WIFI. The RFID readers connected to the ESP modules are listening for scans. Once the User scans (using a card to one of the storylines) one of the readers it will send a package containing 5 bytes via UDP.

The package contains the unique key of the card which was used to scan the reader, the unique id of the scanned reader.

The Laptop is listening for these packages.
When a package comes in it will figure out what needs to happen.
The Laptop keeps track of the main storylines. These are defined in Storylines.js.
This project consists of multiple components.

The Raspberru pi's are setup as http servers. Depending on their location in the installation they are responsible for Handeling the Audio, Video and Lights.

The principle is loosely based on a restfull api. The only difference is that the servers don't send json or other structered content. Instead they keep the http connection open until the action they were asked to do is finished. This is done by sending chunks to the client while the action (playing audio or playing video) is still in progress. Once the audio or video is finished. It will send the end of body containing a status 200.

These services have no knowledge the overall state of the installation. The just answer based on the request that was send. The only state they are aware of is their own state. Busy or not. This makes it decouple and scalable.

1. laptop.js
2. storylines.js
2. raspberrypi
3. videoservice.js
4. lightservice.js

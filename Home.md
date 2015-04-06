Welcome to the coptermanager-arduino wiki!

# Overview
This project involved hacking into a mini quad copter system (Hubson X4) to be able to control it using an Arduino. There were three main stages : 

*  **Building the Transmitter circuit**
*  **Coding to Bind and Fly** 
*  **Controlling through keyboard inputs on a webserver**


## Building the Transmitter Circuit

### Components:
* 1.Amic A7105 Wireless RF 2.4GHz Transceiver Module 2400-2483M 3.3V FSK GFSK
* 2.Breadboard
* 3.Resistor
* 4.Jumper wires
* 5.Solder equipment
* 6.Lab space and patience

The objective is to replace the controller for the quadcopter by the arduino. Thus,we use the arduino coded with the transmit instructions which are then relayed wireless-ly to the copter by an RF Tx module.


### RF module pin config:

![](https://slack-files.com/files-tmb/T03E2PC82-F049ZB81P-00c983509a/a7105_pin_definition_360.png)

|  Symbols  | Function Description             |
|:---------:|:--------------------------------:|
|    GND    |          Ground                  |
|    VDD    |   RF Module Supply Voltage Input |
|    NC     |   No Connection                  |
|    SCS    |   SPI Chip Selection             |
|    SCK    |   SPI Clock                      |
|    SDIO   |   SPI Data I/O                   |
|    GIO1   |   General　Purpose I/O1          |
|    GIO2   |   General Purpose I/O 2          |

The circuit was built on a breadboard.

****For the transmitter the circuit schematic is as follows:

![](https://slack-files.com/files-tmb/T03E2PC82-F047QMWGQ-ed63ad578f/arduino_connections_360.png) 

A more detailed description of the Arduion pins can be found here:

http://arduino.cc/en/uploads/Main/Arduino_Uno_Rev3-schematic.pdf

## Code for Copter Bind and Fly

The copter was coded with a fixed set of instructions describing a particular path. The controls for the throttle, rudder,aileron, elevator are al listed in the code and can be changed to alter the path.

The Bind refers to establishment of connection between the Arduino and the copter. In the initial state the copter has a pair of blue LED's that blink. When the bind is achieved, the LEDs stop blinking. (This is specific to the copter used).

### Flying data is transmitted as 8 byte packets in following format:

| Code | Function |
|:----:|:--------:|
| Byte 0 | throttle 0-255 |
| Byte 1 | Yaw 0-255 |
| Byte 2 | Yaw_trim 0-128 |
| Byte 3 | Pitch 0-255 |
| Byte 4 | Roll 0-255 |
| Byte 5 | Pitch_trim 0-128 |
| Byte 6 | Roll_trim 0-128 |
| Byte 7 | Fly/run 0=fly, 16=run (toggle button on handset) |

The code used can be found using the link :

https://github.com/napsternxg/coptermanager-arduino

Video Demo:
[[https://www.youtube.com/watch?v=K07c37xvlz4]]


## Using Keyboard inputs over a web-based server

Using the same serial protocol we can talk to the copter through the computer as well. The copter is controlled through keyboard inputs on a webserver.

The code can be found here:

https://github.com/napsternxg/coptermanager-simple


## Issues with porting on Galileo

We tried running the same code with same pin connections on the Arduino part of Intel Galileo Gen 2 but we were unsuccessful. The issues is probably with the SPI pin header. 

Some references to the SPI pin issues on Galileo:
http://www.emutexlabs.com/component/content/article?id=203:getting-started-with-intel-galileo-gen-2
Galileo pin config: http://www.intel.com/newsroom/kits/quark/galileo/pdfs/Intel_Galileo_Datasheet.pdf
Arduino pin config: http://arduino.cc/en/main/arduinoBoardUno
Arduino Galileo: http://arduino.cc/en/ArduinoCertified/IntelGalileo

##Next Steps:
1. Build the circuit on a vector board for more robust connections.
2. Experiment with Google Cardboard for the VR factor.

## References
Hubsan X4 hacking: http://www.rcgroups.com/forums/showthread.php?t=1954078

Hubsan X4 TX/RX protocol - https://bitbucket.org/PhracturedBlue/deviation/src/10c40cb9b6712bbfb7e6bac10d1768eb1dc6f732/doc/Hubsan.txt?at=default

http://www.instructables.com/id/Easy-Android-controllable-PC-Interfaceable-Relati/?ALLSTEPS
http://hackaday.com/2013/11/19/hacking-a-cheap-toy-quadcopter-to-work-with-arduino/
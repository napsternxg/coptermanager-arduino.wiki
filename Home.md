Welcome to the coptermanager-arduino wiki!

# Overview
This project involved hacking into a mini quad copter system to be able to control it using an Arduino. There were three main stages : **Building the Transmitter circuit, coding to Bind and Fly the copter and controlling the copter through keyboard inputs on a website.**

## Building the Transmitter Circuit

Components:
1.Amic A7105 Wireless RF 2.4GHz Transceiver Module 2400-2483M 3.3V FSK GFSK
2.Breadboard
3.Jumper wires
4.Solder equipment
5.Lab space and patience

The objective is to replace the controller for the quadcopter by the arduino. Thus,we use the arduino coded with the transmit instructions which are then relayed wireless-ly to the copter by an RF Tx module.

For the transmitter the circuit schematic is as follows:

![](https://slack-files.com/files-tmb/T03E2PC82-F047QMWGQ-ed63ad578f/arduino_connections_360.png) 

Pin config:
Colons can be used to align columns.

| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |

| Pin no.|  Symbols  | Function Description             |
| -------|:---------:|:--------------------------------:|
|   1    |    GND    |          Ground                  |
|   2    |    Vin    |   RF Module Supply Voltage Input |
|   3    |    NC     |   NO Connection                  |
|   4    |    SCS    |   SPI Chip Selection             |
|   5    |    SCK    |   SPI Clock                      |
|   6    |    SDIO   |   SPI Data I/O                   |
|   7    |    GIO1   |   General　Purpose I/O1          |
|   8    |    GIO2   |   General Purpose I/O 2          |
## Code for Copter Bind and Fly
https://github.com/napsternxg/coptermanager-arduino

Video:
[[https://www.youtube.com/watch?v=K07c37xvlz4]]
## Using Keyboard inputs over a web-based server

Video:

## Issues with porting on Galileo

We tried running the same code with same pin connections on the Arduino part of Intel Galileo Gen 2 but we were unsuccessful. The issues is probably with the SPI pin header. 

Some references to the SPI pin issues on Galileo:
http://www.emutexlabs.com/component/content/article?id=203:getting-started-with-intel-galileo-gen-2
Galileo pin config: http://www.intel.com/newsroom/kits/quark/galileo/pdfs/Intel_Galileo_Datasheet.pdf
Arduino pin config: http://arduino.cc/en/main/arduinoBoardUno
Arduino Galileo: http://arduino.cc/en/ArduinoCertified/IntelGalileo


## References
Hubsan X4 hacking: http://www.rcgroups.com/forums/showthread.php?t=1954078

Hubsan X4 TX/RX protocol - https://bitbucket.org/PhracturedBlue/deviation/src/10c40cb9b6712bbfb7e6bac10d1768eb1dc6f732/doc/Hubsan.txt?at=default

http://www.instructables.com/id/Easy-Android-controllable-PC-Interfaceable-Relati/?ALLSTEPS
http://hackaday.com/2013/11/19/hacking-a-cheap-toy-quadcopter-to-work-with-arduino/
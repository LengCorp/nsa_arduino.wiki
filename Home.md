#nsa_arduino wiki!

##Introduction
nsa_arduino is the repository for the alarm unit for the NSA UNO. 

To build the project you will need 3 things:

* An arduino. We used the nano, but it should work with other arduinos too.
* KY-021 MINI Magnetic Smart Car Reed Switch Sensor Module AVR PIC For Arduino TOP
* 433Mhz RF transmitter and receiver link kit for Arduino/ARM/MCU WL

***And here is the wiring:***

![diagram of our build](http://i.imgur.com/8Hdukd3.png)

##The code
The project contains 3 arduino (.ino) files:

* [nsa_arduino.ino](https://github.com/LengCorp/nsa_arduino/wiki/nsa_arduino.ino) - The base file, containing the basic logic, and initialization.
* [oregon.ino](https://github.com/LengCorp/nsa_arduino/wiki/oregon.ini) - Contains the functions needed to communicate using the oregon protocol on 433mhz radio frequency
* [alarm.ino](https://github.com/LengCorp/nsa_arduino/wiki/alarm.ino) - The logic for the magnet sensor. 
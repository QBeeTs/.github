# QBeeTs - A modular decentralized framework for ESP32/M5Stack scientific instruments 

![image](./QBeeT.png)

## Welcome in QBeeTs!
QBeeTs is a project that allows users to assemble their instruments using ESP32/M5Stack microcontrollers and units.

## The components
The project is composed by mainly three components working together:

1) The <strong>QHive</strong> is the python framework that allow to send command and orchestrate sequences to various QBeeTs instruments. 

2) The <strong>QComb</strong> is the communication layer between the QBeeTs and the QHive. The communication is happening in different ways. On the one hand the connection from the QComb and the QHive is granted by an USB serial link to the PC. On the other hand the connection from the a QComb and its QBeeTs is granted via an ESP-NOW links.

3) The <strong>QBeeT</strong> is the fundamental brick of the QHive. It is commonly a M5Stack ESP32 microcontroller (usually an M5Core or an M5Stick) connected to some peripherals (e.g.: a Digital-Analog-Converter) to operate as an actuator or a detector in a physics experiment. For additional information about the supported modes and devices look at its repository.

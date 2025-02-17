# About
This section describes generic concepts of IRIS framework and their real-world representations.

# DeviceBase
This is entry point of your custom software and representation of the device including its commands and other properties. You shall implement a custom device class for each device. A good example could be a Bluetooth Low Energy Heartrate Band - it is a device that has custom event received whenever `HeartRate` service gets notified of new measurement.

Such device should attach to that service notify characteristic, parse data whenever it's received and push the output. Device shall not contain any methods related to BLE communication through dongle or built-in BLE card.

# Protocol
Protocol is representation of data encoding protocol. It's mostly used for custom protocols that can be used with multiple communication interfaces (like simple text line transfer which can easily be used with TCP/IP connection or regular COM port). Where protocol is severely complicated it's usually implemented within **Communication Interface**

# Communication Interface
Communication interfaces are used to implement methods of transferring device data through system peripherals (e.g. BLE dongle or USB Serial Port). This is the heart of the system that takes data, transfers it to device and receives the response. Communication protocols are used to represent system-level interface that device is connected to and act as proxy layer to simplify the communication.

Protocols shall contain no device-specific commands (e.g. "stop the device"). Such commands should be implemented directly on the device unless that command is directly specified in the protocol (some custom protocols may have universal "stop" command). Also it's good place to get protocol-specific access points (such as BLE characteristic).

# DeviceResponseBase
Protocols should communicate with devices using DeviceResponseBase (usually). This class is used to implement custom response handling and validation methods and prevent making big hard-to-read nullable mess in your classes.

Some basic responses are already implemented such as `NoResponse` - when device is not connected or responding or `RequestTimeout`, which occurs when request took longer than expected.

# DataPromise
Represents that device is expected to return specified data. It's a wrapper structure used to quickly check if request was successful and data was received.
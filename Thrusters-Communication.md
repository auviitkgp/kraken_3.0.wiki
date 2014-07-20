# Overview

* We need **I2C Two Wire Interface** for interfacing and controlling 6 thrusters (Seabotix thrusters, they  only    support I2C Communication).
* The advantage of I2C is it needs only 2 wires for interfacing every I2C device and 127 devices can be   interfaced simultaneously on the bus.

# How it Works?
* Consists of a “BUS” (A “bus”, in electronics, is a sort of channel which can carry stuff.  Here bytes and clock pulses) which is responsible for data transmission and its control.
* “Control” of data transmission means “when to send data?” “When to stop all the transmission?” etc.
*  Data is exchanged in form of bits. Normally 8-bit data register is responsible for all the transmission.      However, we also have a 10-bit version available.
* Lines through which data is exchanged are SDA and SCL.
* SDA means Serial Data Line and SCL means Serial Clock Line. SDA is used for data transmission and SCL is used to control data transmission.

## Tutorial in I2C Communication
[I2C Tutorial](http://maxembedded.com/2014/02/09/inter-integrated-circuits-i2c-basics/)

## Datasheet of the Thruster
[Seabotix Thruster Datasheet](https://drive.google.com/file/d/0B2WBV2B10YnAQW9ESWpQZUNIMzg/edit?usp=sharing)

### Sample Code for ATMega16 Microcontroller
```

```
## Introduction
I2C (I-square-C i.e IIC) means inter-integrated communication protocol. This is usually used to communicate between one master and multiple slaves. One of the best things about using I2C is we can reduce the connections (wiring). If you use normal LCD display, you need a total number of connections are 12. If you use I2C LCD display, you need only just 4 connection. By seeing the above example you may know the advantage of I2C protocol. I2C protocol is also known as 2 line protocol.

## Specifications
* I2C Address Range: 2 lines by 16 character [0x20 to 0x27 (Default=0x27, addressable)]
* Operating Voltage: **5V**
* Backlight: White
* Contrast: Adjustable by potentiometer on I2c interface
* Size: 80mm x 36mm x 20mm
* Viewable area: 66mm x 16mm

## Pin Configuration
| Pin No. | Pin Name | Type | Description |
| --- | --- | --- | :--- |
| **1** | **GND** | Power | :--- |
| **2** | **VCC** | Power | --- |
| **3** | **SDA** | I/O | --- |
| **4** | **SCL** | CLK | --- |
| **A0** | **A0** | Jumper | --- |
| **A1** | **A1** | Jumper | --- |
| **A2** | **A2** | Jumper | --- |
| **Backlight** |   | Jumper | --- |
| **Contrast** |   | Pot | --- |

## Address
Some of I2C LCD interfaces have pins (or solder pads) that can be changed to change the address. They are usually labelled as A0-A1-A2 . Here's how the address change from a default 0x27 or 0x3F,  if you connect the address pads together. 

`(1 = Not Connected. 0 = Connected)`
| --- | --- | --- | --- |
| --- | --- | --- | --- |
This page collects some info about the provided hardware to ease the connection of the devices.

## LEDs

Pinout:

S1 - VCC

S2 - Not Connected

U - Not Connected

G - GND

Pins used for traffic light actor:

**Red LED**:    PB 23

**Yellow LED**: PA 15

**Green LED**:  PB 22



## Buttons

Active High (button press => high pulse on S1 or S2).

## Temperature-Sensor TMP006 / Generic I2C Device

SDA - PA16

SCL - PA17

GND - GND

VCC - VCC

## Fan control via PWM

To control the fan via PWM, PA07 is used. Currently we use the following schematic to control the fan using a power MOSFET.
There are some drawbacks in the schematic, mostly noticeable through a high pitch noise.

![Fan Schematic](https://dl.dropboxusercontent.com/u/12835991/fan-schematic.png)

To fix these issues, we should look into this document: [Fan Speed control](http://www.analog.com/library/analogDialogue/archives/38-02/fan_speed.pdf)
This page describes the various components used for the project.

The project needed various parts in order to create essentially a programmable at-home bicycle stand. Because the physical aspect of the project is very important, the components of the project will be listed and described below. 

**Arduino Leonardo**

The microprocessor used for this project was the Arduino Leonardo. The team used this controller over the more common Arduino Uno since the Leonardo utilizes a different chip than the Uno: the Atmega32u4. The difference between this chip and the Atmega328 from the Uno is that the 32u4 has the capability of using the Keyboard.h and Mouse.h libraries on Arduino IDE. This chip is also used in the Arduino Micro, which is a suitable substitute to the Leonardo. The datasheet for the Atmega32u4 can be seen here: https://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-7766-8-bit-AVR-ATmega16U4-32U4_Datasheet.pdf

The device used to measure the rpm of the bike was a wheel encoder. Normally, a Hall sensor is used to measure rpm, and is a suitable substitute to the wheel encoder. The wheel encoder was used however due to its small size allowing the device to be slipped into the chain of the bike. The wheel encoder uses a light beam to detect changes in light, ie a chain link in between the beam. This allows the Arduino to count the number of changes per second to determine the rpm. More information can be found on the separate page for the wheel encoder.

The team decided to use large push buttons to control inputs from the bike handlebar to the computer. A separate team used a joystick to control the analog controls of a game, but the team wanted to use buttons as it would be easier to program different inputs with buttons rather than a joystick. While it takes up more space, it allows more freedom in what can be programmed onto the buttons. 

The bike sits on a purchased bike stand that was designed to allow users to mount any bicycle to the stand to be used. With this, the team could use a bike sourced by one of the members as the primary bicycle, eliminating the need to purchase an at-home bicycle stand such as a peloton. Miscellaneous components include electrical tape, longer wires to route throughout the bike, and a micro-usb cable to connect the mounted Arduino Leonardo to the laptop.
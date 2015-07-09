#DSKDM I2C Keypad/LED

Sends pressed keys on the DSKDM keyboard to an attached Arduino that displays the button presses with LEDs.

## Usage
Both Arduinos need to be powered by 5V. A USB connection to both will suffice. Any button pressed on the membrane keypad will have its corresponding LED light up while turning off all other LEDs. 

## I2C Keypad
As it so happens, the 11 keys + ground connection fit perfectly with 12 digital pins on an Arduino Nano. The Arduino pins are set to INPUT_PULLUP, and when the keys are pressed, each pin on the Arduino is checked. The ribbon cable is connected 1-1, pin 1 starting at the Arduino Nano's GND, and the remaining pins connect to pins D2 - D12. Pins A4 and A5 are connected between both Arduinos to allow I2C pins SCL and SDA to permit communication between the Master Arduino connected to the Keyboard and the Slave Arduino connected to the LED.

## I2C LED
There are 15 LEDs, and each needs a current limiting resistor of approximately 1k Ohms. The same 12 digital pins D2 - D12 + GND are used, as well as 4 analog pins A0 - A3. It is possible to DigitalWrite() to the analog pins, simplifying the code. The same pins A4 and A5 are used for I2C communication.
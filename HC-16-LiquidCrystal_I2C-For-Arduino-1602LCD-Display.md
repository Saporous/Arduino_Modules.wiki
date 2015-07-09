## HC-16 LiquidCrystal_I2C For Arduino 1602LCD Display
A basic implementation of the SainSmart HC-16 breakout board. It uses I2C
to communicate with an Arduino board to display messages on a LCD display.
It currently works with a 20x4 character display, but may be modified to
work on a 16x2 character display. It displays "Hello World!" on two lines,
with a number counter on the bottom right corner.

###To/From HC-16 1602 LCD Display Driver Board

| Wire Color | Wire Description | Arduino Pin (Nano) |
|------------|------------------|--------------------|
| Black      | GND              | GND                |
| Red        | 5V               | 5V                 |  
| Yellow     | SDA              | A4                 |
| Blue       | SCL              | A5                 |

![Left](https://github.com/Saporous/Arduino_Modules/blob/master/HC-16%20LiquidCrystal_I2C%20For%20Arduino%201602LCD%20Display/ArduinoNanoPin_Left.jpg)

###To/From Thermocouple

| Wire Color | Wire Description | Arduino Pin (Nano) |
|------------|------------------|--------------------|
| Black      | GND              | GND                |
| White      | Power            | D2 (5V Output)     |  
| Gray       | Source (SO)      | D4                 |
| Blue       | Chip Select (CS) | D5                 |
| Purple     | Clock (SCK)      | D6                 |

![Right](https://github.com/Saporous/Arduino_Modules/blob/master/HC-16%20LiquidCrystal_I2C%20For%20Arduino%201602LCD%20Display/ArduinoNanoPin_Right.jpg)
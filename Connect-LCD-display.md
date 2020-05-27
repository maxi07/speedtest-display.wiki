To connect a 16x2 display to the Raspberry Pi, follow these steps. We will use four female to female cables. 
**Brown** - **Red** - **Orange** - **Yellow**

> :warning: **Turn the pi off and disconnect from power before conencting any GPIO pins!**

## Connection to Pi
This is what the GPIO setup looks like on my Pi Zero. You can also run the command ```pinout``` to print your GPIO setup in command line.
|Display|Pi|# Pin Pi|
|--|--|--|
|GND|(6)|GND|
|VCC|(2)|5V|
|SDA|(3)|GPIO2|
|SCL|(5)|GPIO3|

<img src="https://raw.githubusercontent.com/maxi07/speedtest-display/master/doc/GPIO.png" align="left"/>

The final result should look similar to this:
<img src="https://raw.githubusercontent.com/maxi07/speedtest-display/master/doc/wiring.JPEG" align="left"/>
## HOW TO SETUP

### 1. Pluging your sensors

After having installed everything, you'll need to connect properly each sensors and button. Depending on what sensor you are using, you'll nedd to modify the code, and to connect each sensors on the right pins. Here is a quick example : ![Example of pins / sensors you can use](https://image.noelshack.com/fichiers/2019/19/4/1557401125-b.png)

Depending of the sensor and the board you'll be using (Using an Arduino is easy, but you could use an other board if you wanted), you'll need to connect each sensor on particular pins. For instance, a HCSR04 sensor is digital, and you will thus need to connect it to a digital pin on your board; on the other hand, a GP2Y0A21YK is an analogic sensor, and you will need to pin it on an analogic pin.

Again, the complete list of supported sensors is availble [here](http://johnny-five.io/api/proximity/); you'll see that some of them are batter than others, as far as precision, range and reliability are concerned.

[Here](https://components101.com/microcontrollers/arduino-uno) is a complete description of the Arduino uno' pins.

### 2. Editing the code for your database

After having connect everything properly, you will finally need to edit your code. 
This is the part you'll need to edit for your sensors ![For setting-up sensors](https://image.noelshack.com/fichiers/2019/19/4/1557402366-a.png)

This is the part you'll need to edit for your database ![Setting-up database](https://image.noelshack.com/fichiers/2019/19/4/1557402368-b.png)




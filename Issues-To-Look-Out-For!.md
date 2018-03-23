While building and testing the prototype for the PiCycleSEAT there were some issues (mainly hardware) which, if you would like to repeat this project for yourself, you should look out for. 

### **1) The Resistive Touch Screen**
The screen used is the 4th revision of the 3.5inch RPi LCD driven by the XPT2046 touch controller. The connector block for this to the RPi pins covers 26 out of the 40 pins including some of the GPIO pins required for the system. The essential pins are only covered but NOT used by the screen. See table of connections below (NC means Not Connected)

![](https://github.com/tamercos/PiCycleSEAT/blob/master/Images%20for%20Wiki/Screen%20Connections.PNG)

To overcome this, investment was required for the "Adafruit Perma-Proto Pi HAT!" and long header pins which allows access to these covered pins after attaching the screen. 

![](https://github.com/tamercos/PiCycleSEAT/blob/master/Images%20for%20Wiki/Proto%20hat.jpg)

### **2) HC-SR04 Ultrasound Sensors**
Half of these sensors purchased were faulty. We have spent considerable time trying to debug the issue and if it is anything we are doing to cause these faults. We can't find anything and it seems to be 'luck of the draw' with them. Watch out. If the code runs but gives unreasonably large or small readings for the ultrasound and causes the code to lag, then either the connection to the HC-SR04 is not stable or the unit is faulty. 

![](https://github.com/tamercos/PiCycleSEAT/blob/master/Images%20for%20Wiki/HC-SR04.jpg)
### **3) Pi Model Compatibility**
Note that this project will not work on the original model of the Raspberry Pi! The system requires models of the Raspberry Pi featuring 40 pins (e.g RPi Model B+, RPi 2, RPi zero, RPi 3). The team had to use some of the budget to purchase a RPi 3. 

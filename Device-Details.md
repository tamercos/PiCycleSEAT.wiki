## Sample Rate
The ultrasonic sensors are set to have a 50Hz sample rate across three channels. This value was deemed sufficient for the application, but can be altered in the code where indicated.

## Latency
There is no noticeable latency between the ultrasonic sensors and the user feedback mechanism. It is estimated that the latency is in the range of a few milliseconds.

## GUI
GUI is implemented using Qt with a refresh rate of 25Hz

## Bus Protocol
Neither I2C or SPI bus protocols were deemed necessary for this application. Signal are sent using GPIO for simplicity of design.

## Low Level Implementation
Userspace due to simpler implementation over kernel


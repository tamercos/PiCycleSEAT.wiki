## Sample Rate
The ultrasonic sensors are set to have a 50Hz sample rate across three channels. This value was deemed sufficient for the application, but can be altered in the code where indicated.

## Latency
There is no noticeable latency between the ultrasonic sensors and the user feedback mechanism. It is estimated that the latency is in the range of a few milliseconds.

## GUI
Through the GUI, the user can vary the detection range of the senors, and deactivate sensors as desired.

The GUI is implemented using Qt with a refresh rate of 25Hz, with no noticeable added latency.

## Bus Protocol
Neither I2C or SPI bus protocols were deemed necessary for this application. Signal are sent using GPIO for simplicity of design.

## Low Level Implementation
Userspace due to simpler implementation over kernel

## Threads
Only one thread is sufficient for the application of this code. While the program is running, RPi load is at ~25%, so load alleviation methods are not required. Additional threads could be introduced if responsiveness was problematic. This may occur if sample rate is increased substantially (beyond the default 50Hz).


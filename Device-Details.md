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

## Optional Implementations

### Buffering
Since the HC-SR04 sensors are suitably stable up to ~3.5m, by limiting the detection range to 3m, buffering of data was no longer necessary. Buffering of data may introduce additional latency which would be detrimental to the operation of the device. Hypothetically, buffering of around 5 samples may be suitable if a detection range beyond 3m is desired.

### Post-processing
Since a broad accuracy of no more than around +-5cm is required, post-processing (low/high pass filters, averaging filter, etc.) was deemed unnecessary. Post-processing may have introduced unwanted latency in return for a more accurate reading, which in this application is redundant.

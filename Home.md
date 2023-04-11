Welcome to the Accelerometer-Gyroscope-ECE-484 wiki!
# Implementing
This library contains code to interface with the MPU6050 and additional libraries for establishing the I2C communication
with the sensor. To use this library, add the simple6050 to your project and include "simple6050.h" in your main program.
## Initialization:
simple6050_setup();
Call from your main setup to initialize the 6050. There are no arguments for this, but if you wish to
change default settings, edit simple6050.h. 
## Read data:
simple6050_read();
Call this whenever you want to take a reading, there are no arguments for this function. The values are stored into float variables:

```
acc_x         - Acceleration values in g's in x direction
acc_y         - Acceleration values in g's in y direction
acc_z         - Acceleration values in g's in z direction
gyro_x        - Acceleration values in g's on x axis
gyro_y        - Acceleration values in g's on y axis
gyro_z        - Acceleration values in g's on z axis
gyroAngleX    - Current angle of x axis, same as roll
gyroAngleY    - Current angle of y axis, same as pitch
gyroAnglez    - Same as yaw, cannot be accurately measured without additional hardware and will experience drift.
```

# Design Process
After obtaining the MPU6050 Sensor on a breakout board and soldering on the standoffs, I wanted to ensure I understood how it worked. I did some research online and found plenty of examples interfacing with it using the Arduino IDE. I found an example by Dejan from howtomechatronics.com that provided a lot of detail about the sensor. [Mechatronics mpu6050 Tutorial](https://howtomechatronics.com/tutorials/arduino/arduino-and-mpu6050-accelerometer-and-gyroscope-tutorial/)
I also looked Adafruit library for the sensor [Adafruit Github Library](https://github.com/adafruit/Adafruit_MPU6050) and used it to write a simple program that uses the Arduino IDE serial plotter to plot the readings for the 6 main values called plotter.ino. This code and the needed libraries are in the cpp folder.

# Problems
Currently, cannot verify readings are correctly transmitted over I2C bus. Need to remove extraneous libraries from other attempts. 
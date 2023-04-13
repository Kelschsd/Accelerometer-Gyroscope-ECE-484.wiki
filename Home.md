# Simple6050
Midterm Project for ECE 484 Embedded systems where I interfaced with the MPU6050 accelerometer and gyroscope sensor. This sensor is a low cost option for measuring orientation and acceleration in three dimensions. The goal of this project was to create a library to allow a user to implement this sensor is a project very easily and with as few function calls and initialization steps as possible. The goal of the library was to setup default values for the sensor's configurations, but also to clearly explain other options if the user wants to change them. This project was also required to be written in C, and be compiled using AVR with the intended microprocessor being an Atmega328p, more than likely on an Arduino Uno.

# Implementing
This library contains code to interface with the MPU6050 and additional libraries for establishing the I2C communication
with the sensor. To use this library, add the simple6050 to your project and include "simple6050.h" in your main program. The wiring used by the code is shown in the image below:
![Depiction of wiring](https://github.com/Kelschsd/Accelerometer-Gyroscope-ECE-484/blob/main/simple6050/media/wiring.PNG)
## Initialization:

```
simple6050_setup();
```

Call from your main setup to initialize the 6050. There are no arguments for this, but if you wish to
change default settings, edit "simple6050.h". 
## Read data:

```
simple6050_read();
```

Call this whenever you want to take a reading, there are no arguments for this function. The values are stored into float variables:

```
acc_x         - Acceleration values in g's in x direction
acc_y         - Acceleration values in g's in y direction
acc_z         - Acceleration values in g's in z direction
gyro_x        - Acceleration values in g's on x axis
gyro_y        - Acceleration values in g's on y axis
gyro_z        - Acceleration values in g's on z axis
gyroAngleX    - Current angle of x axis
gyroAngleY    - Current angle of y axis
gyroAnglez    - Same as yaw, cannot be accurately measured without additional hardware and will experience drift.
roll          - Current angle of x axis
pitch         - Current angle of y axis
accAngleX     - Rotational acceleration about x axis
accAngley     - Rotational acceleration about y axis
```
The variables gyroAngleX and gyroAngleY are exactly the same as roll and pitch respectively. 

## Test Sensor

```
simple6050_test();
```

This method is built in test function to ensure data is being read from the sensor. It takes no arguments, and will print the values of the acceleration and gyroAngle variables to serial. By default this is set at a baud rate of 9600. This is implemented using the included uart in the /libs folder. If this method is not needed, it can be safely removed from the code, along with the uart library.

## Compile and Upload
To compile and upload the code, a compile script called "my_compiler" is included. It takes the arguments <com_port> and <file_to_compile>. An example of how to compile the test program would look like:

```
python my_compiler.py com5 my_tester.c
```

To test the library a test script is also included called "my_tester.c". This runs a test method within the library that prints out all the readings over serial uart, and demonstrates how little setup is needed to initialize the sensor with default settings. All of the needed libraries are in "/libs" folder and are precompiled for the Arduino Uno R3.

# Design Process
## Testing in C++
After obtaining the MPU6050 Sensor on a breakout board and soldering on the standoffs, I wanted to ensure I understood how it worked. I did some research online and found plenty of examples interfacing with it using the Arduino IDE. I found an example by Dejan from [howtomechatronics.com](https://howtomechatronics.com/tutorials/arduino/arduino-and-mpu6050-accelerometer-and-gyroscope-tutorial/) that provided a lot of detail about the sensor.
I also looked at the [Adafruit library](https://github.com/adafruit/Adafruit_MPU6050) for the sensor. From these resources I wrote a library that can be used to easily initialize the sensor with just one function call. This file is called simple6050.h and contains code lines that can be commented out to adjust the default settings, such as sensitivity and the low pass filter cutoff range as desired by the user. I then wrote a test code to plot all of the main readings from the sensor, called cpp_plotter.ino. To run this example, just ensure the libs folder containing simple6050.h is in the same directory. This code and the needed library is in the cpp_plotter folder.
A demonstration video of the plotter is linked in the image below. Click to view:
[![Video Demo of the serial plotter](https://img.youtube.com/vi/h57XJEIw6J0/maxresdefault.jpg)](https://youtu.be/h57XJEIw6J0)

## Writing C Library
After ensuring I had the sensor wired correctly, I moved on to writing the library in c, such that it is able to be compiled using AVR. I found this significantly difficult, especially establishing the I2C communication. I found a library for I2C by [Denis Goriachev](https://github.com/denisgoriachev/i2c_avr). I also utilized a library for printing to serial from the Arduino for debugging purposes written by [Joerg Wunsch](https://people.ece.cornell.edu/land/courses/ece4760/Math/GCC644/DCT/uart.c). To compile and upload the program to an Arduino Uno R3, I modified a python script written by my professor Peter Jamieson. Currently, the sensor is stuck in sleep mode, and cannot take readings. This was verified by using a logic analyzer on the I2C bus and directly reading the communication between the sensor and Arduino. Acknowledgements are sent and received after communications, but the data is always 0 for all registers. The MPU6050 sensor does powerup into a sleep mode where readings are not taken. This mode is disabled by writing to the PWR_MGMT_1 register. However I was unable to change this value. I believe the problem is in the implementation of the I2C library. An image of the data being sent is below. 
![Signal Analyzer Output](https://github.com/Kelschsd/Accelerometer-Gyroscope-ECE-484/blob/main/simple6050/media/data_ack.PNG)

# Problems
I2C Communication is established, but cannot write to sensor to turn off sleep mode. This prevents the sensor from taking readings.
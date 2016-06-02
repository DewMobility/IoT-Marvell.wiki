
## Overview
This documents provides consolidated information about Marvell's MW300 Based AWS IoT Starter Kit and interface logic, software, and testing for Grove sensors.

## Where to get H/W?
### [The Marvell EZ-Connect MW302 IoT Starter Kit](http://www.marvell.com/microcontrollers/aws-iot-starter-kit/)
Powered by AWS IoT is available for sale globally on Amazon.com.

### [Marvell's AWS IoT Starter Kit Documentation](https://github.com/marvell-iot/aws_starter_sdk/wiki)
Quick documentation to understand and SDK and setup AWS account and h/w to interact with AWS IoT Cloud.

### [Supported Grove Sensors](http://www.seeedstudio.com/wiki/Grove_System)
Sensors of your choice you can select and get if from here.

## System Architecture for Sensor Interface
[AWS-IoT](http://docs.aws.amazon.com/iot/latest/developerguide/what-is-aws-iot.html) provides a standard framework to exchange the event notification across the devices through cloud. you can find more information about AWS IoT System architecture [here](http://docs.aws.amazon.com/iot/latest/developerguide/aws-iot-how-it-works.html). [Marvell AWS IoT STARTER SDK](https://github.com/marvell-iot/aws_starter_sdk) provides sample applications that may help you to understand how to handle H/W IPs of MW300 like UART, GPIOS, I2C, SPI to communicate with sensor hardware. It also contains sample application to post the push button sensory events to the AWS cloud. It contains all necessary software for MW300 to build, debug and flash your custom application on the target board. More details on this can be found [here](https://github.com/marvell-iot/aws_starter_sdk/wiki)

![](http://s17.postimg.org/cnj0g5qzj/sensorinterface_layer_block_diag.jpg)

#### Sensor Interface layer for AWS IoT applications.
Each sensor is different of its kind and is a transducer that converts sensory information into the electrical signal (digital or analog). These sensors are interfaced with the MW300 through any of available H/W IPs on the board (for ex: GPIO, ADC, IEC etc...). Whereas the code to grab the information from the sensor is hardware specific (we call it as a **Sensor Low Level Driver**) that interacts with the sensor h/w for initialization and configuration and then further to read sensor data periodically. **Sensor Interface Layer** is a **middleware**, a thin layer of interface between AWS IoT APIs used in the application layer and the sensor low level driver.  

**Sensor Interface Layer** provides an APIs to be used in the main application and the hooks to interface **Sensor low level driver**. The interface is very flexible so that you can register multiple sensors seamlessly to report multiple sensory events over AWS IoT Cloud. It also provides an abstraction layer for Sensor Low Level Driver and rest of the s/w stack.

In brief, a sensor developer should only worry and focus on the sensor development and achieving desired accuracy and he should just delegate all communication related dependencies and handling to the upper layers. 

##### Sensor Low level Driver for AWS IoT applications
This is a set of one c file and one h that has mostly sensor h/w specific code. It has mainly register, init and scan APIs to interface with upper layer. Then it can have the code specific to the senor to capture the sensory information, that may vary case to case.

You can create such pair of file for each driver to be supported, the sample code templates are as below.
sensor_template_drv.c
sensor_template_drv.h

There are few Grove sensor already supported in the SDK, you can find them 

## Software
### Marvell AWS IoT STARTER SDK:
Developers can get started with the [Marvell AWS IoT Starter SDK](https://github.com/marvell-iot/aws_starter_sdk) available at github. The starter SDK will allow developers to quickly prototype their IoT device concept by using the IO interfaces available on the development kit. The SDK includes libraries to connect the kit to a Wi-Fi network and then establish a secure, bi-directional communication to the AWS cloud and interface to the various IoT related services offered by AWS

### Marvell's AWS IoT Starter Kit to Interface Grove Sensors
This is a short [quick start guide](https://github.com/prafullawadaskar/aws_starter_sdk/wiki/Marvell's-AWS-IoT-Starter-Kit-to-Interface-Grove-Sensors) that helps to setup Grove sensors to work with Marvell's AWS IoT Starter Kit to report the sensor data to AWS cloud

### Support
The support is available on email or chat at github
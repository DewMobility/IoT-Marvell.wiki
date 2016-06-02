# Introduction and Overview
Welcome to Marvell's AWS IoT Starter Kit to Interface Grove Sensors
This documents is a quick start guide that helps to setup Grove sensors to work with Marvell's AWS IoT Starter Kit to report the sensor data to AWS cloud

## H/W Overview
###[Marvell MW302 IoT Starter Kit Powered by AWS](http://www.amazon.com/Marvell-MW302-IoT-Starter-Powered/dp/B0168DLQHI)
This is the main board Powered by AWS IoT is available for sale globally on Amazon.com. All the sensors need to be interfaced to this board.

![](http://www.marvell.com/microcontrollers/assets/MW302_Kit-sm1.jpg)

### [BASE-SHILD: Base Shield V2](http://www.seeedstudio.com/depot/Base-Shield-V2-p-1378.html)
Since the connector used on the Marvell's IoT Starter Kit Board is different than that of the interface provided on Grove Sensors, this board is used, it offers easy connections to the multiple sensors

![](http://www.seeedstudio.com/depot/bmz_cache/b/b8312e50059ec7b2f092ac35939228d3.image.530x397.jpg)

### [Jumper Wires M/F](https://www.sparkfun.com/products/9385)
You will need these jumper wires to connect signals from MW300 board to the BASE Shield

![](https://cdn.sparkfun.com/r/140-140/assets/parts/9/6/1/2/12794-00.jpg)

### [Grove Environmental Sensors](http://www.seeedstudio.com/wiki/GROVE_System#Environmental_Monitoring)

| S.N. | Grove Sensor | Image | Datasheet | Wiki |
| ---- | --- | --- | --- | --- |
| 1. | [Grove - Barometer Sensor (BMP180)](http://www.seeedstudio.com/depot/Grove-Barometer-Sensor-BMP180-p-1840.html) | ![](http://www.seeedstudio.com/depot/bmz_cache/0/086c36df006cbb637a4b43c1ee5306d7.image.200x150.jpg) | [Datasheet](http://www.seeedstudio.com/wiki/images/7/7e/BMP180.pdf) | [WiKi](http://www.seeedstudio.com/wiki/Grove_-_Barometer_Sensor_(BMP180)) |
| 2. | [Grove - Temp&Humi Sensor](http://www.seeedstudio.com/wiki/Grove_-_Temperature_Sensor) | ![](http://www.seeedstudio.com/wiki/images/thumb/2/2d/Temp_and_Humi_Sensor.jpg/200px-Temp_and_Humi_Sensor.jpg) | Datasheet | WiKi |
| 3. | [Grove - CO2 Sensor](http://www.seeedstudio.com/depot/Grove-CO2-Sensor-p-1863.html) | ![](http://www.seeedstudio.com/depot/bmz_cache/b/b5971e112839f4c413de827fdc420e24.image.200x150.jpg) | Datasheet | WiKi |
| 4. | [Grove - Gas Sensor(MQ9)](http://www.seeedstudio.com/depot/Grove-Gas-SensorMQ9-p-1419.html) | ![](http://www.seeedstudio.com/wiki/images/thumb/d/db/Twig_-_Gas_Sensor%28MQ5%29.jpg/200px-Twig_-_Gas_Sensor%28MQ5%29.jpg) | Datasheet | WiKi |
| 5. | [Grove - Light Sensor](http://www.seeedstudio.com/depot/Grove-Light-Sensor-p-746.html) | ![](http://www.seeedstudio.com/wiki/images/thumb/1/1c/Twig-Light.jpg/200px-Twig-Light.jpg) | Datasheet | WiKi |
| 6. | [Grove - Temperature Sensor V1.2](http://www.seeedstudio.com/wiki/Grove_-_Temperature_Sensor_V1.2) | ![](http://www.seeedstudio.com/wiki/images/thumb/6/6e/Bgtemp1.jpg/200px-Bgtemp1.jpg) | [Datasheet](http://www.seeedstudio.com/wiki/images/a/a1/NCP18WF104F03RC.pdf) | [WiKi](http://www.seeedstudio.com/wiki/Grove_-_Temperature_Sensor_V1.2) |
| 7. | [Grove_-_3-Axis_Digital_Accelerometer(±1.5g)](http://www.seeedstudio.com/depot/twig-3axis-accelerometer-p-765.html?cPath=144_146) | ![](http://www.seeedstudio.com/wiki/images/thumb/b/bb/3_aix_acc.jpg/200px-3_aix_acc.jpg) | [Datasheet](http://garden.seeedstudio.com/images/e/ee/MMA7660FC.pdf) | [WiKi](http://www.seeedstudio.com/wiki/Grove_-_3-Axis_Digital_Accelerometer(%C2%B11.5g)) |

# Assembling the Hardware
### Connecting Sensors to the Base Shield

| S.N. | Grove Sensor | Socket on the Base Shield |
| ---- | --- | ---|
| 1. | Grove - Barometer Sensor (BMP180) | Connect on any of I2C socket |
| 2. | Grove - Temp&Humi Sensor | Connect on D4 socket |
| 3. | Grove - CO2 Sensor | Connect on UART socket |
| 4. | Grove - Gas Sensor(MQ9) | Connect on A3 socket |
| 5. | Grove - Light Sensor | Connect on A2 socket |
| 6. | Grove - Temperature Sensor | Connect on A0 socket |
| 7. | Grove - 3-Axis_Digital_Accelerometer(±1.5g) | Connect on any of I2C socket |

Below picture show all the sensors connected to the Base Shield

![](http://s14.postimg.org/516qk5trl/IMG_20160204_192608.jpg)

### Connecting Base Shield to the MW300_RD board

| S.N. | Signal | HD2 Pin on MW300_RD | HD4 Pin on MW300_RD | Connection on the BASE-SHIELD |
| ---- | --- | ---| --- | ---|
| 1. | 3.3V |  | 2 | BASE-SHIELD:J17:Pin5(3.3V) |
| 2. | 1WIRE (IO-00) |  | 5 | BASE-SHIELD:J20:Pin5(D4) |
| 3. | GND |  | 6 | BASE-SHIELD:J17:Pin2(GND) | 
| 4. | UART2_RXD (IO-48) |  | 21 | BASE-SHIELD:J20:Pin2(TX) |
| 5. | UART2_TXD (IO-49) |  | 23 | BASE-SHIELD:J20:Pin1(RX) |
| 6. | GPIO47 (IO-47) |  | 25 | BASE-SHIELD:J18:Pin4(Analog-3) |
| 7. | GPIO42 (IO-42) |  | 27 | BASE-SHIELD:J18:Pin2(Analog-1) |
| 8. | GPIO43 (IO-43) |  | 29 | BASE-SHIELD:J18:Pin3(Analog-2) |
| 9. | SDA (IO-04) | 3 |  | BASE-SHIELD:J19:Pin9(SDA) |
| 10. | SCL (IO-05) | 5 |  | BASE-SHIELD:J19:Pin19(SCL) |

![](http://s18.postimg.org/sopstskhl/BS_MW300_RD_Con_Diag.jpg)

**_Please make sure connections are firm and there are no loose contacts_**

Below picture gives brief idea about how to do connections

![](http://s28.postimg.org/5qlzqblnh/IMG_20160204_192707.jpg)

With this your hardware is ready to use, the next step is to prepare a development setup and flash the relevant software on the board.

# Software Build and Run
### Development Setup with the host
1. Connect MW300_RD board to the Linux host using USB-Mini cable to the JTAG-UART USB interface on the MW300_RD board
1. This will power up the board, Please validate LED on BASE Shield (green) glows, if it doesn’t then check the power switch on the Base Shield board is toward 3.3V

### Preparing the Marvell AWS-IoT-Kit Source code with sensor support
git pull it directly from github using below command:

                 git clone https://github.com/prafullawadaskar/aws_starter_sdk.git

### Building Firmware binaries with Grove sensor support
1. Once you git gull the source, switch to the folder

                 cd aws_starter_sdk

1. Clean the project

                 make clean

1. Build the firmware for all sensor support

                 make SEN_OCC=y SEN_CO2=y SEN_GAS=y SEN_PRESSURE=y SEN_LIGHT=y SEN_TEMPR=y

you can customize your build for selecting few of them, for ex: CO2 and Gas Sensors are 5V operated, so let's say if you with to build the firmware only for them then you should use-

                 make SEN_CO2=y SEN_GAS=y

1. As a result of successful build, you will get binaries to flash on the board.

### Flashing firmware binaries on Marvell MW302 IoT Starter Kit
1. download the flash image [aws_starter_sdk-2015_11_04.blob](https://github.com/marvell-iot/aws_starter_sdk/releases/download/2015_12_08/aws_starter_sdk-2015_12_08.blob)

1. Flash it on the board using below process

                ./wmsdk/tools/OpenOCD/flash.py -f aws_starter_sdk-2015_12_08.blob

2. Then flash newly build firmware on the top of it

                ./wmsdk/tools/OpenOCD/flash.py --mcufw ./bin/mw302_rd/aws_starter_demo.bin

3. Reboot or Re-power the board, you will find Orange LED flashing on the board slowly, this indicates board is now ready to use

### Configuring the board for AWS IoT Connectivity
Follow the documentation [here](https://github.com/marvell-iot/aws_starter_sdk/wiki) to setup your AWS account, IOT things and setup the kit to establish connection.

Once the successful connection is established with the AWS IoT Infrastructure, the sensors will start pushing the information to the cloud.

Now you can disconnect your board from the development setup and do the standalone testing.
 
### Executing and testing the results
#### Powering up the board
Power up the MW300_RD board using any of the power supply option provided on the board. The board can be powered using standard USB-Mini connector or 5VC through RCA Jack.

#### Seeing the results on debug console
1. Hook up any serial console (like minicom, or hyperterminal ) to see the debug logs from the board (Serial Port Configuration:115200/8N1).
1. Re-Power up or Reset the board, this will reboot the system and you will see the sensors events being generated and posted to the AWS cloud on your debug console.
1. Please note that scanning a sensor and sending a relevant data to the AWS cloud will be only done if your board is successfully connected to the AWS cloud
1. Using debug console you can see what data is being generated and posted to the AWS cloud
1. Below are sample test results those are captured from the debug console for your reference

* [Test log for ADC based Temperature Sensor (make SEN_TEMPR=y)](http://s000.tinyupload.com/?file_id=05823520305774658906)
* [Test log for ADC based Light Sensor (make SEN_LIGHT=y)](http://s000.tinyupload.com/?file_id=03962066528218263080)
* [Test log for ADC based Gas Sensor (make SEN_GAS=y)](http://s000.tinyupload.com/?file_id=00512649497357702662)
* [Test log for I2C based Pressure Sensor (make SEN_PRESSURE=y)](http://s000.tinyupload.com/?file_id=04818343977242733060)
* [Test log for I2C based 3-Axis_Digital_Accelerometer Sensor (make SEN_ACC=y)](http://s000.tinyupload.com/?file_id=05905979737430672832)
* [Test log for UART based CO2 Sensor (make SEN_CO2=y)](http://s000.tinyupload.com/?file_id=03351349396714574498)
* [Test log for 1WIRE Protocol based Temperature&Humidity Sensor (make SEN_TH=y)](http://s000.tinyupload.com/?file_id=50250452625542871097)

#### Seeing the results on AWS IoT
Please refer **Working with Thing Shadows (Simulating an app)** Section in the [Getting Started Guide](https://github.com/marvell-iot/aws_starter_sdk/wiki/Getting-Started-Guide)

# Software Design and Architecture
## Software
### Marvell AWS IoT STARTER SDK:
Developers can get started with the [Marvell AWS IoT Starter SDK](https://github.com/marvell-iot/aws_starter_sdk) available at github. The starter SDK will allow developers to quickly prototype their IoT device concept by using the IO interfaces available on the development kit. The SDK includes libraries to connect the kit to a Wi-Fi network and then establish a secure, bi-directional communication to the AWS cloud and interface to the various IoT related services offered by AWS

#### What is the sample app? What does the sample app do?
**Sample app** are simple applications provided in the Marvell AWS IoT STARTER SDK, that helps developers to understand how to use available H/W IPs on MW300 development platform. There are several apps bundled with the SDK including **aws_starter_demo**. Sample app explains/helps how to crate a custom applications for specific need using different software features provided in the SDK

#### How do you use it with AWS IoT Service?
**aws_starter_demo** is one of the app bundled in the SDK that can be used to connect a device "Thing" to the AWS-IoT Cloud infrastructure through WiFi communication channel through MW300. You can find more detailed documentation on this [here](https://github.com/marvell-iot/aws_starter_sdk/wiki)
 
## System Architecture for Sensor Interface
[AWS-IoT](http://docs.aws.amazon.com/iot/latest/developerguide/what-is-aws-iot.html) provides a standard framework to exchange the event notification across the devices through cloud. you can find more information about AWS IoT System architecture [here](http://docs.aws.amazon.com/iot/latest/developerguide/aws-iot-how-it-works.html). [Marvell AWS IoT STARTER SDK](https://github.com/marvell-iot/aws_starter_sdk) provides sample applications that may help you to understand how to handle H/W IPs of MW300 like UART, GPIOS, I2C, SPI to communicate with sensor hardware. It also contains sample application to post the push button sensory events to the AWS cloud. It contains all necessary software for MW300 to build, debug and flash your custom application on the target board. More details on this can be found [here](https://github.com/marvell-iot/aws_starter_sdk/wiki)

![](http://s17.postimg.org/cnj0g5qzj/sensorinterface_layer_block_diag.jpg)

### Sensor Interface Layer.
Each sensor is different of its kind and is a transducer that converts sensory information into the electrical signal (digital or analog). These sensors are interfaced with the MW300 through any of available H/W IPs on the board (for ex: GPIO, ADC, IEC etc...). Whereas the code to grab the information from the sensor is hardware specific (we call it as a **Sensor Low Level Driver**) that interacts with the sensor h/w for initialization and configuration and then further to read sensor data periodically. **Sensor Interface Layer** is a **middleware**, a thin layer of interface between main application layer and the multiple sensors supported through sensor low level drivers.  

**Sensor Interface Layer** provides an APIs to be used in the main application and the hooks to interface 
#### Sensor Interface Layer APIs

| S.N. | API | Description |
| ---- | --- | ---| --- | ---|
| 1. | int sensor_drv_init(void) | This API need to called once during initialization by the application layer |
| 2. | int sensor_event_register(struct sensor_info *sevnt) | This API is used to register Sensor Low Level Driver with the Sensor interface layer, for each sensor to be supported their must be one register call |
| 3. | int sensor_msg_construct(char *src, char*dest, int len) | Generally this API is called from the **Publish thing state to shadow** context of AWS IoT application. If there is a diff observed between two successive sensor readings, a JSON object will be constructed to post over AWS-IoT Cloud | 
| 4. | void sensor_inputs_scan(void) | This API is used to perform Sensor Scan operation, all the registered sensors will be scanned in a sequence |
| 5. | int sensor_event_unregister(struct sensor_info *sevnt) | Not implemented, reserved for future use cases |

### Sensor Low level Driver
The interface is very flexible so that you can register multiple sensors seamlessly to initialize, scan and report multiple sensory events using JSON object. It also provides an abstraction layer for Sensor Low Level Driver and rest of the software for better code management.

In brief, a sensor developer should only worry and focus on the sensor development and achieving desired accuracy and he should just delegate all communication related dependencies and handling to the upper layers. 

**Sensor Low level Driver** is nothing but a set of one c file and one header file that has mostly sensor h/w specific code. It has mainly register, init and scan APIs to interface with upper layer. Then it can have the code specific to the senor to capture the sensory information, that may vary case to case.

#### Sensor Low Level Driver Data structure

                 `/* Struct to hold each sensor event data */`
                 `struct sensor_info {`
                 	`char event_curr_value[64];`
                 	`char event_prev_value[64];`
                 	`char *property; /*JSON Name of event */`
                 	`/* Sensor Low Level Driver Interfacing APIs */ `
                 	`int (*init)(struct sensor_info *sevent);`
                 	`int (*read)(struct sensor_info *sevent);`
                 	`int (*write)(struct sensor_info *sevent);`
                 	`int (*exit)(struct sensor_info *sevent);`
                 	`struct sensor_info *next;`
                 `};`

#### Sensor Low Level Driver APIs
Sensor Low Level Driver Data structure provides a call back mechanism through function points to be executed by Sensor Interface Layer whenever is needed
 
| S.N. | API | Description |
| ---- | --- | ---| --- | ---|
| 1. | int (*init)(struct sensor_info *sevent) | This is a callback function, will be executed by the Sensor Interface Layer in the context of sensor_event_register API, All H/W initialization to be performed in this callback |
| 2. | int (*read)(struct sensor_info *sevent) | This is a callback function, will be executed by the Sensor Interface Layer in the context of sensor_inputs_scan operation, generally sensor is polled through this API to read it's value periodically |
| 3. | int (*write)(struct sensor_info *sevent) | Reserved for future use cases | 
| 4. | int (*exit)(struct sensor_info *sevent) | Reserved for future use cases |

You can create such pair of file for each driver to be supported, the sample code templates are as below.

[sensor_template_drv.c](https://github.com/prafullawadaskar/aws_starter_sdk/tree/master/wmsdk/external/sensors/src/sensor_template_drv.c)

[sensor_template_drv.h](https://github.com/prafullawadaskar/aws_starter_sdk/tree/master/wmsdk/external/sensors/incl/sensor_template_drv.c)

There are few Grove sensor already supported in the SDK, you can find them [here](https://github.com/prafullawadaskar/aws_starter_sdk/tree/master/wmsdk/external/sensors/src/grove).

### Support
The support is available on email or chat at github (https://github.com/marvell-iot)

### TODO List
1. Low Level Drivers for Light sensor, NTC based temperature sensors and Gas sensors are interfaced on ADC channels, and those needs calibration for desired level of accuracy for the readings which are not done in the current implementation. This need to be addressed with some reference source for cross verification.
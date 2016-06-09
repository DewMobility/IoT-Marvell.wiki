## Setting up AWS IoT support environment with MW302

1. As per our observations we found that MAC OS and Linux platform are suitable for developing IoT applications over Windows platform.
2. First step to start development and testing with IoT starter kit is to setup development host. Follow the link for [Development Host Setup](https://github.com/DewMobility/IoT-Marvell/wiki/Development-Host-Setup#development-hosts).
3. Download or clone aws_starter_sdk by git command: git clone https://github.com/DewMobility/IoT-Marvell
4. Connect marvel kit to USB port of your system and you can see two green LED's glowing and an yellow LED blinking slowly.
5. Setup serial console.
   * To see USB connections use the command: _sudo dmesg | grep ttyUSB_
   * To configure minicom use the command: _sudo minicom -s_
   * Perform the following settings:

      ```
    | A -    Serial Device      : /dev/ttyUSB1
    | B – Lockfile Location     : /var/lock
    | C -   Callin Program      :
    | D -  Callout Program      :
    | E -    Bps/Par/Bits       : 115200 8N1
    | F – Hardware Flow Control : No
    | G – Software Flow Control : No
```

    then exit.
6. Create AWS account and go to AWS IoT in management console after successful signin to AWS.
7. Now follow the link https://github.com/marvell-iot/aws_starter_sdk/wiki/Getting%20Started%20Guide to start with simple board LED control demo.
8. To test the sensors demo follow the link [Sensor Interfacing with MW302](Sensor Interfacing with mw302).

### Using VMware
1. For provisioning and configuring the marvell IoT starter kit, browser of the home OS must be used. i.e., if You are running VMware on an Windows machine then browser of Windows machine must be used for provisioning of the IoT starter board.

2. Clone the latest version of AWS SDK to work with.

3. Make sure that development host setup has been done and required environments are installed on your Linux system  (Ex: Python, JDK, arm-gcc-non-eabi).

4. Check internet connections.

### Using Marvell IoT Starter Kit

1. Connect your Marvel kit only after virtual machine (Linux) boots up.

2. Then configure serial port using command _sudo minicom –s_ then reset the kit by pressing RESETn button.

3. Make sure that the kit is connected to home wi-fi successfully by checking the message in minicom window.

4. Make sure all wiring connections are proper and sensors are connected to specified ports of the base shield.

5. Make sure that green LED on the base shield is turned ON which indicates the power connection to the base shield.

### Program execution

1. Flashing blob file on to the board erases all previous programs running on the board and also the configuration details therefore after flashing the blob file press reset button of the kit and provisioning has to be done again to start.

   ```
    Note: 
      * Download blob file and place it in wmsdk/tools/OpenOCD folder.
      * If the command ./wmsdk/tools/OpenOCD/flash.py -f aws_starter_sdk-2015_12_08.blob 
        gives error then try 
        sudo ./wmsdk/tools/OpenOCD/flash.py -f aws_starter_sdk-2015_12_08.blob
```

2. To build an application _make_ command is used with the filename of the application.

3. After building application it must be loaded on to the IoT starter board using the command 
_./wmsdk/tools/OpenOCD/flash.py --mcufw ./bin/mw302_rd/filename.bin_
and press reset button on the starter kit.

    ```
    Note:
      * make clean: Erases all binary files generated previously and stored in library.

      * make: Builds all apps in directory and generates binary files which 
        will be stored in lib.

      * make APP=app_name: Builds a specific App (Ex. Make SEN_LIGHT=y).
```

While executing make command if any error occurs indicating missing package arm-none-eabi then follow below steps to install toolchain.

       Step1: Inside Ubuntu, open a terminal and input
              "sudo add-apt-repository ppa:team-gcc-arm-embedded/ppa"

       Step2: Continue to input
              "sudo apt-get update"

       Step3: Continue to input to install toolchain
              "sudo apt-get install gcc-arm-embedded"

To remove installed toolchain, just input "sudo apt-get remove gnu-arm-embedded".
To update the toolchain, just repeat above step2 and step3.


For any troubleshoot errors follow the steps in [Troubleshoot](Troubleshoot).
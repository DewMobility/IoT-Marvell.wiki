The first step for developing your applications with the SDK is to cross-compile the application firmware, along with the SDK, on your host computer. Once the application firmware is generated it can be loaded on the development board (starter kit) using the tools provided by the SDK. Once the application starts running, it can be debugged using the serial console on the development host.

## Development Hosts
Windows, Linux and Mac are supported as development hosts. This is the host that will be used to build the firmware and then load/execute the generated firmware on the development board. The following pages capture the setup instructions that install the various packages on the development host. 
* [Development Host Setup Linux ] (Linux Development Host Setup)
* [Development Host Setup Mac] (Mac Development Host Setup)
* [Development Host Setup Windows] (Windows Development Host Setup)

## Cross-compiler Toolchain
Apart from installing development host specific drivers and packages as mentioned above, an ARM cross-compiler toolchain should be installed on the development host. The SDK supports the GCC Compiler Toolchain. The toolchain for GNU ARM is available from: https://launchpad.net/gcc-arm-embedded
* Download the toolchain for your development host from https://launchpad.net/gcc-arm-embedded
* Make sure that the toolchain is added to your environment path. 

***
Next: [Developing with the SDK] (Developing with the SDK)
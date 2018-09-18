# What is The System Development kit
TheSDK is a development and testing framework for electronic systems. It is primarily targeted for design and testing of integrated circuits and Systems on Chip (SoC's). The operation principle of TheSDK is depicted in the Figure below.

![TheSDK block diagram](https://github.com/TheSystemDevelopmentKit/thesdk_template/blob/master/doc/Pics/bitmaps/TheSDK_block_diagram.png)

## Operation principle
TheSDK supports the system design by "testing first" principle. Design is started by writing a system test bench and simple model for the design under test with Python or Matlab. Gradually the implementation details are added to the DUT by introducing analog circuit model or RTL level descriptions of digital circuitry. Circuit level simulations are executed by calling external simulators like Spectre, Eldo or Questasim. This makes it possible to write the test cases and analyses for the system only once, and carry out the circuit developement with those tests from beginning to end.

After the circuit is manufactured, it is intended that the signal sources and analyzers are replaces with measurement equipment, and the same tests are carried out for the actual hardware within the same framework.

## System modeling and design exploration
It is eveident that high level programming lanquages provide good tools for system modeling. In addition, it is intended to develop interface classes for Berkeley Analog Generator [BAG](https://github.com/ucb-art) and [Chisel3](https://github.com/freechipsproject/chisel3) RTL generators to enable closed-loop design optimization and desing exploration with real hardware.

## Project status in brief
Most of the developement has been carried out for Python v3.6
Matlab is in principle supported but because of limited resources, the matlab classes are really intheir infancy.

## Release schedule
Being newbie in software project management. I currently propose two annual major release dates: Janauary 16, and June 14

## Roadmap for the next major release
* Support for Eldo circuit simulator
* Support for Spectre circuit simulator
* Interface classes for Berkeley Analog Generator
* Interface class for Chisel3 RTL generator

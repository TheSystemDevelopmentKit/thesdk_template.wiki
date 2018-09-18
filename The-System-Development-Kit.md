# What is The System Development Kit
TheSDK is a development and testing framework for electronic systems. It is primarily targeted for design and testing of integrated circuits and Systems on Chip (SoC's). The operation principle of TheSDK is depicted below.

![TheSDK block diagram](https://github.com/TheSystemDevelopmentKit/thesdk_template/blob/master/doc/Pics/bitmaps/TheSDK_block_diagram.png)

## Operation principle
TheSDK supports the system design by "testing first" principle. Design is started by writing a system test bench and simple model for the design under test with Python or Matlab. Gradually the implementation details are added to the DUT by introducing analog circuit model or RTL level descriptions of digital circuitry. Circuit level simulations are executed by calling external simulators like Spectre, Eldo or Questasim. This makes it possible to write the test cases and analyses for the system only once, and carry out the circuit development with those tests from beginning to end.

TheSDK also aims for full support of system measurements. The intended operation is that once the circuit or system is manufactured, the signal sources and analyzers of TheSDK model are replaced with measurement equipment, and the same tests are carried out for the actual hardware within the same framework. However, this requires a measurement hardware driver libraries that are to be developed. V1.0 does not support measurements.

### Modular system description with objects
As TheSDK targets hardware modeling, every instance can be thought as a piece of equipment or hardware, as depicted below
 ![](https://github.com/TheSystemDevelopmentKit/thesdk_template/blob/master/doc/Pics/bitmaps/TheSDK_operation_principle.png)
The object can contain almost anything, but it should follow two principles.
1. Inputs and outputs are pointers
2. Object, i.e. intance of a class has a method that takes the value of an input pointer, manipulates it and assigns it to the value of the output pointer.

This make is possible to first implement the connections between the objects, i.e. system components, and then pass the signals by calling the run methods of the objects in controlled order. The call sequence control of the the components ultimately form a scheduler, but currently this control is up to user. 

Reader is strongly encouraged to clone the repository and to run the simulations as described in the README. That is a simple example case in were a chain of inverters is simulated with python, verilog, and vhdl. Even you would not have access to rtl simulator, the python example is sufficient to demonstrate the operation principles of TheSDK.

## System modeling and design exploration
It is eveident that high level programming lanquages provide good tools for system modeling. In addition, it is intended to develop interface classes for Berkeley Analog Generator [BAG](https://github.com/ucb-art) and [Chisel3](https://github.com/freechipsproject/chisel3) RTL generators to enable closed-loop design optimization and desing exploration with real hardware.

## Project status in brief
Most of the developement has been carried out for Python v3.6
Matlab is in principle supported but because of limited resources, the matlab classes are really in their infancy.

## Release schedule
Being newbie in software project management. I currently propose two annual major release dates: Janauary 16, and June 14

## Roadmap for the next major release is roughly
* Support for Eldo circuit simulator
* Support for Spectre circuit simulator
* Interface classes for Berkeley Analog Generator
* Interface class for Chisel3 RTL generator

For details, check [Release 1.1 project](https://github.com/orgs/TheSystemDevelopmentKit/projects/1)

## A bit longer term term roadmap
* (File) IO wrapper generators for rtl and analog simulators.
* Server based RTL simulation enabling single-sample push-pull and multi-tool feedback simulations.
* Collection of _general_ building blocks at least for sources and analyzers.
* Implementation sharing. In principle, any block following the TheSDK module structure should be pluggable to any TheSDK system description.


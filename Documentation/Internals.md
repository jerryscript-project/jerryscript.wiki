# Overview

The concept of the Internet of Things is becoming more and more popular. According to reports of global corporations, there will be from 25 to 75 billion devices on the Internet of Things by 2020. Existence of a unified platform for developing applications of the IoT is essential. Popularity of JavaScript language in modern web, both on client and server sides, implies that providing JavaScript-based platform for the IoT is beneficial.

JerryScript engine is conceived as a part of web platform for the IoT. As things, in the IoT, can refer to a wide variety of devices, including the smallest ones, the engine should satisfy strict requirements:
* Capable to run on MCU (ARM Cortex M)
* Only few kilobytes of RAM available to the engine (<64 KB RAM)
* Constrained ROM space for the code of the engine (<200 KB ROM)
* On-device compilation and execution

The engine provides access to peripherals from JS. To support variety of devices, the Common Peripheral API, providing access to sensors and actuators, is defined.

# High Level Architecture
There are several main components of the engine:
* JavaScript parser
* Execution engine
  * Virtual Machine
  * ECMA

<center><img src="img/engines_high_level_design.jpg" alt="" style="height: 250px;" /></center>  

On diagram presented above is shown interaction of major components of software system: Parser and Runtime.
* Parser performs translation of input ECMAScript application into bytecode with specified format (refer to [Bytecode](https://github.com/Samsung/jerryscript/wiki/Bytecode) and [Parser](https://github.com/Samsung/jerryscript/wiki/Parser) page for details).
* Prepared bytecode is executed by Runtime engine that performs interpretation (refer to [Virtual Machine](https://github.com/Samsung/jerryscript/wiki/Virtual-Machine) and [ECMA](https://github.com/Samsung/jerryscript/wiki/ECMA) pages for details).

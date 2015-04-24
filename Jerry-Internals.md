# 1. High Level Architecture
There are several main components of the engine:
* JavaScript parser
* Execution engine
  * Virtual Machine
  * ECMA

<center><img src="img/engines_high_level_design.jpg" alt="" style="height: 250px;" /></center>  

On diagram presented above is shown interaction of major components of software system: Parser and Runtime.
* Parser performs translation of input ECMAScript application into bytecode with specified format (refer to [Bytecode](./bytecode.htm) and [Parser](./parser.htm) page for details).
* Prepared bytecode is executed by Runtime engine that performs interpretation (refer to [Virtual Machine](./virtual-machine.htm) and [ECMA](./ecma.htm) pages for details).

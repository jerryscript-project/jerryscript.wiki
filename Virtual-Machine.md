# Virtual machine

Virtual machine executes bytecode by interpreting instructions one by
one. Bytecode is a continuous array of instructions, divided into blocks
of fixed size. Main loop of interpreter calls `opfunc_*` for every
instruction. This function returns completion value and position of the
next instruction.

![Bytecode storage](img/bytecode_storage.jpg)
<center>
<img src="img/bytecode_storage.jpg" alt="" style="height: 300px;" />
</center>
<center>
Bytecode storage
</center>

Instruction can have up to three operands which are represented by idx
values. Meaning of idx value depends on opcode and can be the following:

-   id of a temporary variable (register)
-   id of literal (quiried form serializer, specific to every block of
    bytecode)
-   type of assigned value, id of number/string literal or simple value
    (in op\_assignment)
-   type of meta and corresponding arguments (in op\_meta)
-   idx pair may represent opcode position

During execution every function of the source code has associated
interpreter context, which consists of the following items:

-   current position (byte-code instruction to execute)
-   'this' binding (ecma-value)
-   lexical environment
-   is\_strict flag (is current execution code strict)
-   is\_eval\_code\_lag (is current execution mode eval)
-   min\_reg\_num, max\_reg\_num - range of idx-s used for "registers"
-   stack frame (array of "register" values)

Main routines of the virtual machine are:

-   `run_int` - starts execution of Global code (main program).
-   `run_int_from_pos` - executes specified code scope
    (global/function/eval), expects the following arguments: starting
    position, 'this' binding, lexical environment.
-   `run_int_loop` - interpretation loop.

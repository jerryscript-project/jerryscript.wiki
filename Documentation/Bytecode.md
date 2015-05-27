# Byte-code
Every instruction of bytecode consists of opcode and up to three operands. Operand (idx) can be either a "register" or a string literal, specifying identifier to evaluate (i.e. `var //Storage idx`). General structure of instruction is shown on the picture.  
<center><img src="img/bytecode_view.jpg" alt="" style="width: 400px;" />  </center>
<center>Structure of instruction</center>

Special kinds of instructions are described below.

## Arithmetic/bitwise-logic/logic/comparison/shift
Arithmetic instruction can have the following structure:  

<center><img src="img/bytecode_arithmetic.jpg" alt="" style="width: 400px;" />  </center>
<center>Arithmetic instructions</center>

where dst/left/right/value identify an operand.

## Control (jumps)
Control instructions utilize two bytes to encode jump location. Destination offset is contained inside `offset_high` and `offset_low` fields.  

<center><img src="img/bytecode_control.jpg" alt="" style="width: 400px;" />  </center>
<center>Control instructions</center>

Condition jump checks `cond value` field, which identifies an operand, and performs a jump if the operand has `true` value.

## Assignment

Assignment instructions perform assignment of immediate value (contained inside instruction) to the operand, which is marked as `idx` on the picture.

<center><img src="img/bytecode_assignment.jpg" alt="" style="width: 400px;" />  </center>
<center>Assignment instruction</center>

Type of the immediate value is encoded in the `type` field of instruction. The following values are supported:
- "simple value" (see ECMA types encoding)
- small integer/negative small integer
- number literal/negative number literal
- sring value, initialized by string literal ("literal idx")
- "Srorage idx"

## Exit

Exit instruction serves to stop the execution and exit with a specified status.

<center><img src="img/bytecode_exit.jpg" alt="" style="width: 400px;" />  </center>
<center>Exit instruction</center>

Exit instruction is employed in following cases:
- at script end (exit with "succesful" stats);
- in script assertion fail handling code (exit with "fail" status)

## Native call (intrinsic call)

Native call instruction is used to call intrinsics. Arguments are not encoded directly inside this instruction, instead they follow it as special "meta" instructions (see the according section). Id of desired intrinsic is encoded in the `intrinsic id` field.

<center><img src="img/bytecode_native.jpg" alt="" style="width: 400px;" />  </center>
<center>Native call instruction</center>


## Function call/Constructor call

Function/constructor call are utilized to perform calls to functions and constructors. Destination operand is encoded in `dst` field. Operand `name_idx` specifies the name of the function to call. Arguments are encoded the same way as in native call instruction.

<center><img src="img/bytecode_fcall.jpg" alt="" style="width: 400px;" />  </center>
<center>Function/constructor instruction</center>


## Function declaration

Function declarations are represented by special kind of instructions. Function name and number of arguments are located in `name_idx` and `arg_list` fields respectively.

<center><img src="img/bytecode_fdecl.jpg" alt="" style="width: 400px;" />  </center>
<center>Function declaration instruction</center>

## Function expression

Very similar to function declaration. But additionally contains destination (`dst`) field and `name` operand is optional, because anonymous functions are possible.

<center><img src="img/bytecode_fexpr.jpg" alt="" style="width: 400px;" />  </center>
<center>Function expression instruction</center>

## Return from function/eval

Return instructions perfrom unconditional return from function/eval code. Return value can be specified (`idx` field).

<center><img src="img/bytecode_ret.jpg" alt="" style="width: 400px;" />  </center>
<center>Return instruction</center>

## "Meta" (special marker opcode)

<center><img src="img/bytecode_meta.jpg" alt="" style="width: 400px;" />  </center>
<center>Meta instruction</center>

Meta instructions are usually utilized as continuations of other instructions. Depending on `type` field, meta instruction can have the following meaning:

- 'this' argument (for calls in a.f() form, a = this), put right after call opcode
- varg (encodes an argument for calls and array declarations (`arg1` - storage idx) / parameters name for function decl/expr (`arg1` - literal idx, i.e. string))
- carg_prop_data / varg_prop_getter / varg_prop_setter - name (literal idx) and value/getter/setter (storage idx) of a property (see also: object declaration)
- end_with / function_end / end_of_try_catch_finally - end offset of 'with' block/function/try_catch_finally sequence
- catch / finally - start of catch/finally block and offset to the end of the block
- strict code - placed at the start of a scope's code if the source code contains 'use strict' at the beginning

## Delete

JavaScript delete operator is modeled with delete instruction in the bytecode. There are two types of delete instruction, applied either to element of lexical environment or to object's property.

<center><img src="img/bytecode_delete.jpg" alt="" style="width: 400px;" />  </center>
<center>Delete instructions</center>

## This binding (evaluate "this")
This binding instruction writes value of "this" to the `dst` operand.

<center><img src="img/bytecode_binding.jpg" alt="" style="width: 400px;" />  </center>
<center>This instruction</center>

## typeof (typeof operation)

Typeof instruction executes JavaScript operator with the same name. Result is written to the `dst` operand.

<center><img src="img/bytecode_typeof.jpg" alt="" style="width: 400px;" />  </center>
<center>typeof instruction</center>

## with block

To specify bounds of "with" block, a pair of instructions is used. "With" instruction specifies its start. Followed by a number of arbitrary instructions, the block ends with `end_with` meta instruction.

<center><img src="img/bytecode_with.jpg" alt="" style="width: 800px;" />  </center>
<center>with block and instruction</center>

## try block

Try block consists of try instruction, followed by a number of arbitrary instructions, meta instruction `catch` or `finally` or both of them, separating catch and finally blocks respectively and meta instruction `end_try_catch_finally`, which finishes the whole construction.

<center>
<img src="img/bytecode_try.jpg" alt="" style="width: 800px;" /></center>
<center>try block and instruction</center>

## Object declaration

Obect declaration instruction represents object literal in JavaScript specification. It consists of `op_obj_decl` instruction, followed by a list of `prop_data`, `prop_getter` and `prop_setter` meta instructions. A series of instructions which evaluate property values can precede meta instructions. Number of meta instructions, e.g. number of properties, is specified in the `prop_num` field.

<center>
<img src="img/bytecode_obj.jpg" alt="" style="width: 800px;" /></center>
<center>Object declaration instruction</center>

## Arguments and array declarartion

The strategy descibed in previous section is also used for encoding of arguments in function/constructor calls and elements in array declarations.
See the according pictures.

<center>
<img src="img/bytecode_arguments_array.jpg" alt="" style="width: 800px;" /></center>
<center>Arguments/array elements representation</center>

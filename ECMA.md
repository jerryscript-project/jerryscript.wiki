# 4. ECMA

ECMA component of the engine is responsible for following notions:
- Data representation
- Runtime representation
- GC

## Data representation

The major structure for data representation is `ECMA_value`. Lower two bits of this structure encode value tag, which determines the type of the value:

* simple
* number
* string
* object

<center>
<img src="img/ecma_value.jpg" alt="" style="width: 300px;" /></center>
<center>ECMA value representation</center>

The immediate value is placed in higher bits. "Simple value" is an enumeration, which consists of the following elements:
- undefined
- null
- true
- false
- empty
- array_redirect (implementation defined, currently unused, for array storage optimization)

For other value types higher bits of `ECMA_value` structure contain compressed pointer to the real value.

### Compressed pointers

Compressed pointers were introduced to save heap space. They are possible because heap size is currently limited by 256 KB, which requires 18 bits to cover it. ECMA values in heap are aligned by 8 bytes and this allows to save three more bits, so that compressed pointer consumes 15 bits only.

<center>
<img src="img/ecma_compressed.jpg" alt="" style="width: 300px;" /></center>
<center>Heap and ECMA elements</center>

ECMA data elements are allocated in pools (pools are allocated on heap)
Chunk size of the pool is 8 bytes (reduces fragmentation).

### Number

There are two possible representation of numbers:
- 4-byte (float, compact profile - no memory consumption, but hardware limitations)
- 8-byte (double, full profile)

Several references to single allocated number are not supported. Each reference holds its own copy of a number.

### String

String values are encoded by 8-byte structure, which contains the following fields:

- references counter - each stack (and non_stack) reference is counted (upon overflow, string is duplicated)
- is_stack_allocated - some temporary strings are stack_allocated to reduce loading of memory (perf)
- container - type of actual string storage/encoding
- hash - hash, calculated from two last characters (for faster comparison (perf))
- literal identifier - actual string is in the literal storage
- magic_string_id - string is equal to one of engine's magic strings
- uint32 - string is represented with unsigned integers (useful for array indexing)
- number_cp (compressed pointer to number) - string is represented with floating point number
- collection_cp - string is stored in one or several pool's chunks (see also: chars collection, collection header, collection chunk)
- concatenation_1_cp, concatenation_2_cp - pointers to two strings (parts of concatenation)

### Object / Lexical environment


Object and lexical environment structures, 8 bytes each, have common (GC) header:
- Stack refs counter
- Next object/lexical environment in list of objects/lexical environments
- GC's visited flag
- is_lexenv flag

Remaining fields of these structures are different and are shown on the picture.

<center>
<img src="img/ecma_object.jpg" alt="" style="width: 600px;" /></center>
<center>Object/lexical environment structure</center>

### Property of an object / description of a lexical environment variable

While objects comprise of properties, lexical environments consist of variables. Both of these units are tied up into lists. Unit types could be different:
- named data (property or variable)
- named accessor (property)
- internal (implementation defined)

All these units occupy 8 bytes and have common header:
- type - 2 bit
- next property/variable in the object/lexical environment (compressed pointer)

The remaining parts are differnt:
<center>
<img src="img/ecma_object_property.jpg" alt="" style="width: 600px;" /></center>
<center>Object property/lexcial env. variable</center>

### Collections

ECMA runtime utilizes collections for intermediate calculations. Collection consists of a header and a number of linked chunks, which hold collection values.

Header occupies 8 bytes and consists of:

- compressed pointer to the next chunk
- number of elements
- rest space, aligned down to byte, is for first chunk of data in collection

Chunk's layout is following:

- compressed pointer to next chunk
- rest space, aligned down to byte, is for data stored in corresponding part of the collection

### Internal properties:

- [[Class]] - class of the object (ECMA-defined)
- [[Prototipe]] - is stored in object description
- [[Extensible]] - is stored in object description
- [[CScope]] - lexical environment (function's variable space)
- [[ParametersMap]] - arguments object -0 code of the function
- [[Code]] - where to find bytecode of the function
- native code - where to find code of native unction
- native handle - some uintptr_t assosiated with the objec
- [[FormalParameters]] - collection of pointers to ecma_string_t (the listof formal parameters of the function)
- [[PrimitiveValue]] for String - for String object
- [[PrimitiveValue]] for Number - for Number object
- [[PrimitiveValue]] for Boolean - for Boolean object
- built-in related:
  - built-in id - id of built-in object
  - built-in routine id - id of built-in routine
  - "non-instantiated" mask - what built-in properties where notinstantiated yet (lazy instantiation)
  - extention object identifier

### LCache

LCache is a cache for property variable search requests.

<center>
<img src="img/ecma_lcache.jpg" alt="" style="width: 400px;" /></center>
<center>LCache</center>

Entry of LCache has the following layout:
- object pointer
- property name (pointer to string)
- property pointer

Caches's row is defined by string's hash. When a property access occurs, all row's entries are searched by comparing object pointer and property name to according entry's fields, full comparison is used for property name.

If corresponding entry was found, its property pointer is returned (may be NULL - in case when there is no property with specified name in given object).
Otherwise, object's property set is iterated fully and corresponding record is registered in LCache (with property pointer if it was found or NULL  otherwise).

## Runtime

ECMA-defined runtime operations are implemented mostly with routine having the following signature:

`ecma_completion_value_t ecma_op_* ([ecma_value_t argumants])`  
or  
`ecma_property_t * ecma_op_[find/get]*_property (objs, name string, ...)`  

However, there could be some combinations.

### Completion value

Many algorithms/routines described in ECMA return a value of "completion" type, that is triplet of the following form:

<center>
<img src="img/ecma_completion.jpg" alt="" style="width: 600px;" /></center>
<center>ECMA completion</center>

Jerry introduces two additional completion types:
- exit - produced by exitval opcode, indicates requst to finish execution
- meta - produced by meta instruction, used to catch meta opcodes in interpreter loop without explicit comparison on every iteration (for example: meta 'end_with')

### Value management and ownership

Every value stored by engine is assosiated with virtual "ownership" (that is responsibility to manage the value and free it when is is not needed, or pass ownership of the value to somewhere)

| Value type                                          | "Alloc" op                                                                     | "Free" op                                                                            |
|-----------------------------------------------------|--------------------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| Number                                              | ecma_alloc_number                                                              | ecma_dealloc_number                                                                  |
| String                                              | ecma_copy_or_ref_ecma_string                                                   | ecma_deref_ecma_string                                                               |
| Object                                              | ecma_ref_object (for on_stack references) on_heap references are managed by GC | ecma_deref_object (for on_stack references) on_heap references are managed by GC     |
| Property                                            |   (ownership is strongly connected with corresponding object)                 |  (ownership is strongly connected with corresponding object)                        |
| Simple value                                        | no memory management                                                           | no memory management                                                                 |
| ecma_value (including values contained in completion value) | ecma_copy_value                                                                | ecma_free_value                                                                      |

Initially, value is allocated by its owner (i.e with ownership).
Value, passed in argument is passed without ownership.
Value, returned from function is returned with ownership.
Rules for completion value are the same as rules for values, contained in them.

## Opcode handler structure

Most ocode handlers consists of the following steps:
1. Decode instruction (i.e. extract "idx"-s)
2. Read input values from variables/registers
3. Perform necessary type conversions
4. Perform calls to runtime
5. Save execution result to output variable
6. Increment opcode position counter
7. Return completion value.

Steps 2-5 can produce exceptions.
In this case execution is continued ater corresponding FINALIZE mark, and competion value is set to thow exception.

## Exception handling

Operations that could produce exceptions should be performed in one of the following ways:
- wrapped into ECMA_TRY_CATCH block:  
   `ECMA_TRY_CATCH (value_returned_from_op, op (... ),`  
   `ret_value_of_the_whole_routine_handler)``  
   `...`
   `ECMA_FINALIZE(value_returned_from_op);`  
   `return ret_value;`
- `ret_value = op(...);`
- manual handling (for special cases like interpretation of opfunc_try_block).

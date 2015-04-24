#Parser

The parser is implemented as recursive descent parser. The parser does not build any type of Abstract Syntax Tree. It converts source JavaScript code directly into byte-code.

The parser consists of three major parts:
- lexer,
- parser itself
- opcodes dumper;

and two minor ones:
- syntax errors checker

and
- serializer.

These four (except the parser itself) components are initialized during `parser_init` call (jerry-core/parser/js/parser.cpp).

This initializer requires two following subsystems to be initialized: memory allocator and serializer. The need for allocator is clear. The serializer resets internal bytecode_data structure(jerry-core/parser/js/bytecode-data.h). Currently bytecode_data is singleton. During parsing it is filled by data which is needed for further execution:

* Byte-code - array of opcodes (`bytecode_data.opcodes`).
* Literals - array of literals (`bytecode_data.literals`).
* Strings buffer (`bytecode_data.strings_buffer`) - literals of type `LIT_STR` contain pointers to strings, which are located in this buffer.

The following is brief review of the mentioned components. See more concise description in the following chapters.

* **Lexer**  
The lexer splits input file (given as the first parameter of the parser_init call) into sequence of tokens. These tokens are then matched on demand.
* **Opcodes dumper**  
This component does necessary checks and preparations, and dumps opcodes using serializer.
* **Serializer**  
The serializer puts opcodes, prepared by the dumper, to a continuous array that represents current scope's code. Also it provides API for accessing byte-code.
* **Syntax error checker**  
This is bunch of simple die-on-error checks.

After initialization `parser_parse_program` (jerry-core/js/parser.cpp) should be called. This function performs the following steps (so-called parsing steps) for all scopes (global code and functions):

1.  Initialize a scope.
2.  Do pre-parser stage.
3.  Parse scope code.

After every scope is processed, parser merges all scopes into single byte-code array.

Two new entities were introduced - scopes and pre-parser.

*  There are two types of scopes in the parser: global scope and function declaration scope. Notice that function expressions do not create a new scope in terms of the parser. A reason why is described below.
Parsing process starts on global scope. If a function declaration occurs string the process, new scope is created, this new scope is pushed to a stack of current scopes; then steps 1-3 of parsing are performed. Note, that only global scope parsing shall merge all scopes into a byte-code. All scopes are stored in a tree to represent a hierarchy of them.
* Pre-parser. This step performs hoisting of variable declarations.  First, it dumps `reg_var_decl` opcodes. Then it goes through the script and looks for variable declaration lists. For every found variable in the scope (not in a sub-scope or function expression) it dumps var_decl opcode. After this step byte-code in the scope starts with optional `'use strict'` marker, then `reg_var_decl` and several (optional) `var_decls`.

Due to some limitations of the parser, some parsing functions take `this_arg` and/or `prop` as parameters. They are further used to dump `prop_setter` opcode.

During parsing all necessary data is stored in either stacks or scope trees.

After parsing of whole program, the parser merges all scopes into a single byte-code, hoisting function declarations in process. This task, so-called post-parser, is performed by `scopes_tree_raw_data` (jerry-core/js/scopes-tree.c) function. For further information about post-parser, check opcodes dumper section.

Currently the parser does not support labeled statements and for-in loops.  
_Hints:_
* _Labelled statements – First, add function to parse the statement into parser. Second, create function to store opcode\_counter of the statement inside a stack by opcodes dumper. Third, add syntax checker of this kind of statement. Four, support break-to-label and continue-to-label, note, that they should not reuse current break/continue stacks, create different ones! Finally, drop stored opcode counter from the stack._
* _For-in loops. The simplest way to support them is adding a new opcode and, probably, a meta to store loop’s end. In parser’s side just implement parse\_for\_in function._

# Lexer

The lexer splits input string on set of tokens. The token structure (jerry-core/parser/js/lexer.h) consists of three elements: token type, location of the token and optional data.

* Token type (`type`). Every token has its own specific type that is used by the parser to build the byte-code. All token types are listed in lexer.h header file.
* Location of token (`locus`). It is just an index of first token's character at a string that represents the program.
* Token specific data (`uid`) is hold by the corresponding literal. There are several huge types of tokens: identifier/string/number/boolean literal, small integer, keyword and punctuator.
* Punctuators do not need any data, it is already implicitly stored in the token type.

Identifiers/string/number literals are represented by their uids (unique identifiers), which is an index of a literal inside an internal literals stack. This stack is moved to bytecode_data after parsing.

Boolean literal is simple, data (`uid`) contains only 0 or 1 for false or true accordingly.
Finally, for small integers (0-255), data (`uid`) represents their value. The matching algorithm is straightforward - look at the first character of new token, recognize the type, and then just match the rest. Comments and space characters (except new line) are ignored, so they produce no token. The algorithm uses two pointers: buffer and token_start. The first one points to the next character of the input, the other one points to the first character of token, being matched, so-called current token.

The next token is matched only on demand, so there is no different scanner stage. However, every token is matched twice - during pre-parsing and parsing stages. Currently the lexer does not support any encoding except ASCII.  
_Hint: To enable the support a programmer should just replace every occurrence of 'char' keyword (in terms of C programming language) to ecma_char_t._

Also the lexer does not support regular expressions.
_Hint: To enable the support, the parser shall provide a hook to the lexer, that shows whether a regexp literal is allowed at current context. Note, that if both regexp and division operation are allowed, the lexer should return a regexp._

# Opcodes dumper

It is a quite high level wrapper for the serializer. It was introduced to split functionality of parsing and dumping opcodes. To understand how opcodes dumper works, one should be acquainted with the byte-code layout (see the corresponding description).

The main data structure of the dumper is an operand (jerry-core/parser/js/opcodes-dumper.h). Operand can represent either variable (i.e. literal) or temporary register (tmp). The most annoying thing of the dumper is a difference between these types.

Byte-code is divided into blocks of fixed size (`BLOCK_SIZE` in jerry-core/parser/js/bytecode-data.h) and each block has independent encoding of variable names, which are represented by 8 bit numbers - uids.
Operands are encoded as uids in each opcode (see the `opcode_t` structure).
As byte-code decomposition into blocks is not possible until parsing is finished, uids can't be calculated on the fly. Therefore literal operands are encoded by literal indexes (`literal_index_t` - index in the global literals array) during parsing. In the post-parser stage these indexes are converted to block specific uids.

During parsing scopes tree structure is constructed (see `scopes_tree_int` in the jerry-core/parser/js/scopes-tree.h). Each tree node comprises of its byte-code and list of child scopes. While final byte-code is the plain array of `opcode_t` structures, byte-code in tree nodes is represented by the list of `op_meta` structures. Op\_meta structure wraps `opcode_t` with an array of 3 values (result, operand_1 and operand_2), which holds literal indexes, so that literal operands could be encoded.

In each dump\_\* function (jerry-core/parser/js/opcodes-dumper.h) the dumper checks for the operand type and dumps appropriate op\_meta to the scopes tree using serializer. The dumper also keeps opcode counters of rewritable opcodes inside a bunch of stacks. It dumps an op\_meta and pushed an opcodes counter of the op\_meta to a stack in functions with a name like dump\_\*\_for\_rewrite, then pops an opcode counter from the stack, retrieves op\_meta by the dematerializer and rewrites necessary fields of opcodes in functions with names like rewrite\_\*.

The post-parser merges scopes into a single byte-code. For each scope it first dumps a header of the scope, which consists of optional func_decl with function_end opcode pair, optional ‘use strict’ marker, `reg_var_decl` and optional `var_decls`. Then it recursively dumps sub-scopes. Finally, it dumps the remainder of opcodes. The byte-code is split into blocks with fixed size; each block has its own counter of literals. While dumping opcodes the post-parser replaces LITERAL_TO_REWRITE markers with this counter’s value.

_Hints:_
* _In order to use a stack instead of tmps, the dumper should use a different operand, in other words, tmp operand should be replaced with the stack operand. Also the parser should count stack usage and drop unused data from the stack._

* _All functions that call dump_tripple_address can be replaced by the one. However, there is no sense to create old-style dump_opcode_N functions in order to simplify the dumper since this operation increases complicity of the parser._

# Serializer

Serializer dumps literals collected by the lexer to bytecode_data, is used by the dumper to dump or rewrite op_metas to a current scope. There is no much to say about this component.

# Syntax Errors Checker

This component is just checks for syntax errors defined in the specification. It uses stacks to store necessary data, for example arguments names.

# Known Issues
* Lexer issue: 1..toString() should produce TOK_NUM(1.0) TOK_DOT TOK_NAME("toString") TOK_LEFT_PAREN TOK_RIGHT_PAREN To fix this, change checks in parse_name (libjsparser/lexer.c)
* Exit with ERR_PARSER if syntax error occurs. To fix this, first, change exit calls in macros defined in libjsparser/syntax-errors.h header file. Then move all tests from tests/jerry/255 folder to tests/jerry/<ERR_PARSER error code> folder.
* Allow telling of reference error occurrence to interpreter (for example, 1=1). Just add a parameter to throw opcode and handle this type of errors in parse_assignment_expression (libjsparser/parser.c).
* Emit compact profile error on arguments objects. Add check to parse_name (libjsparser/lexer.c) function.
* S12.14_A16_T6.js – Fix skip_braces (libjsparser/parser.c)
* Variable declaration inside braces – Fix prepares_scope (libjsparser/parser.c). Skip object literals only.
* switch (this){ case this:} function $_(_){{}} – Fix add_current_token_to_string_cache (libjsparser/lexer.c).
* switch (this?this:this,this){ case this: default: {} case \_:} – Fix skip\_case\_clause\_body (libjsparser/parser.c)
* `if (_ || this) var _ = this; else {}` – Add check for TOK\_SEMICOLON to either parse\_variable\_declaration\_list or parse\_statement (libjsparser/parser.c).
* switch (this){}this||this; - Fix parse\_switch\_statement (libjsparser/parser.c). It should save token after TOK\_CLOSE\_BRACE.

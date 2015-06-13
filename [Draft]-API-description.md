##### jerry_init #####

###### Summary ######

Initializes Jerryscript engine, making possible to run JS code and perform operations on JS values. 

###### Prototype ######

```void jerry_init (jerry_flag_t flags);```

`flags` - combination of various engine configuration flags:
 - JERRY_FLAG_MEM_STATS - dump memory statistics;
 - JERRY_FLAG_ENABLE_LOG - enable logging;
 - JERRY_FLAG_SHOW_OPCODES - print compiled byte-code;
 - JERRY_FLAG_EMPTY - no flags, just initialize in default configuration.

###### See also ######
 - jerry_cleanup

###### Example ######

```
 {
   jerry_init (JERRY_FLAG_ENABLE_LOG);

   // ...

   jerry_cleanup ();
 }
```
<br />
##### jerry_cleanup #####

###### Summary ######

Finish JS engine execution, freeing memory and JS values.

JS values, received from engine, are inaccessible after the cleanup.

###### Prototype ######

```void jerry_cleanup (void)```

###### See also ######
 - jerry_init

<br />
##### jerry_parse #####

###### Summary ######
Parse specified script to execute in Global scope.

###### Prototype ######

```bool jerry_parse (const char* source_p, size_t source_size)```
 - `source_p` - string, containing source code to parse;
 - `source_size` - size of the string, in bytes.

###### See also ######
 - jerry_run

###### Example ######
```
 {
   jerry_init (JERRY_FLAG_ENABLE_LOG);

   char script [] = "print ('Hello, World!');";
   jerry_parse (script, strlen (script));

   jerry_run ();

   jerry_cleanup ();
 }
```
<br />
#####  #####

###### Summary ######
###### Prototype ######

``` ```
###### See also ######
###### Example ######
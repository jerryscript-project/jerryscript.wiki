##### jerry_init #####

###### Summary ######

Initializes Jerryscript engine, making possible to run JS code and perform operations on JS values. 

###### Prototype ######

```jerry_init (jerry_flag_t flags);```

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
 
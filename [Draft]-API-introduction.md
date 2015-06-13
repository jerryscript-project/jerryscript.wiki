# Embedding #
The Jerryscript JS engine can be embedded into any application, providing way to run JavaScript in large range of environments - from desktops to low-memory microcontrollers.

###### Let's watch on the simplest way to start a JS script in your application: ######

```
#include "jerry.h"

bool
run_js (const char js_code [])
{
  jerry_init (JERRY_FLAG_EMPTY);

  bool is_syntax_ok = jerry_parse (js_code, strlen (js_code));

  if (syntax_ok)
  {
    jerry_completion_code_t ret_code = jerry_run ();

    return true;
  }
  else
  {
    return false;
  }

  jerry_cleanup ();
}

int
main (int argc, char **argv[])
{
  run_js ("print ('Hello, World!');");
}
```

Hello, World!

<br />
###### Ok, now let's move to something more functional ######

Let's construct simple JS shell.


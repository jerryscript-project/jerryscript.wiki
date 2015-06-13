# Embedding #
The Jerryscript JS engine can be embedded into any application, providing way to run JavaScript in large range of environments - from desktops to low-memory microcontrollers.

###### Let's watch on the simplest way to start a JS script in your application: ######

```
#include <string.h>
#include "jerry.h"

int
main (int argc, char **argv[]) {
  char script [] = "print ('Hello, World!');";

  jerry_init (JERRY_FLAG_EMPTY);

  jerry_parse (script, strlen (script));
  jerry_run ();

  jerry_cleanup ();
}
```

Hello, World!

<br />
###### Ok, now let's move to something more functional ######

Let's construct simple JS shell.

```
#include <stdio.h>
#include <string.h>
#include "jerry.h"

static void
print_value (const jerry_api_value_t *value_p) {
  // printing JS value
}

int
main (int argc, char **argv[]) {
  jerry_init (JERRY_FLAG_EMPTY);

  char cmd [256];
  while (fgets (cmd, sizeof (cmd), stdin) != NULL) {
    if (strcmp (cmd, "quit") == 0) {
      break;
    }

    jerry_api_value_t ret_val;

    jerry_completion_code_t status = jerry_api_eval (cmd, strlen (cmd),
                                                     false, false,
                                                     &ret_val);

    if (status == JERRY_COMPLETION_CODE_OK) {
      /* 'eval' completed successfully */
      print_value (&ret_val);
      jerry_api_release_value (&ret_val);
    } else {
      /* evaluated JS code thrown an exception and didn't handle it with try-catch-finally */
      printf ("Unhandled JS exception occured\n");
    }
  }

  jerry_cleanup ();

  return 0;
}
```
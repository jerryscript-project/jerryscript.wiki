This page tracks the final version of the API discussed in #964.

```
/**
 * Jerry log levels. The levels are in severity order
 * where the most serious levels come first.
 */
typedef enum
{
  JERRY_LOG_LEVEL_ERROR,     /* Jerry will terminate after the message is printed */
  JERRY_LOG_LEVEL_WARNING,   /* a request is aborted, but the engine continues its operation */
  JERRY_LOG_LEVEL_DEBUG,     /* 1st level debug messages */
  JERRY_LOG_LEVEL_DDEBUG,    /* 2nd level debug messages */
  JERRY_LOG_LEVEL_DDDEBUG,   /* 3rd level debug messages */
  JERRY_LOG_LEVEL_TRACE      /* logging internal statistics */
} jerry_log_level_t;

/**
 * Print a string to the console. The function should implement a printf-like
 * interface, where the first argument specifies the log level (jerry_log_level_t),
 * and the second argument specifies a format string on how to stringify the rest
 * of the parameter list.
 *
 * Example: a libc-based port may implement this with vprintf().
 */
void jerry_port_log (int level, const char *fmt, ...);

/**
 * Jerry time zone structure
 */
struct
{
  int time_zone_offset; /* minutes from west */
  int time_zone_daylight_saving_time; /* daylight saving time */
} jerry_time_zone_t;

/**
 * Get timezone and daylight saving data
 *
 * @return true  - if success
 *         false - otherwise
 */
bool jerry_port_get_time_zone (jerry_time_zone_t *);

/**
 * Get system time
 *
 * @return milliseconds since Unix epoch
 */
unsigned long int jerry_port_get_current_time ();

/**
 * TODO: Jerry context functions
 *       Jerry-API is probably affected.
 */
```
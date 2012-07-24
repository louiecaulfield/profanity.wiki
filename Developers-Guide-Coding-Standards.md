### Directory Structure

All source files go in `src`, all tests go in `tests`.

Both of these directories are flat, there is no further hierarchy.

### File names

C source files and header files are all lower case with underscores where spaces would help readability:

`chat_log.c`

`chat_log.h`

### Source file layout

C source files `*.c` should follow the following layout:

```
File name and license information

System includes

Library includes

Profanity includes

Static variables

Static function prototypes

Functions
```
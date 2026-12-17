# C

## Types, operators, expressions

## Variable names
```c
int 2pac = 2; // names can't start with digit

int very_long_variable = 3 // use _ for long variables
int _foo = 3; // _ counts as letter but shouldn't be used because libraries use it

int Foo = 3; // different from foo
int foo = 4; // different from Foo

int abcdefghijlmnopqrstuvxy12345 = 0; // at least 31 chars are significant
// keywords are reserved, can't say: int if = 0;

int apples = 5; // 5 apples
int attempts = 2; // choose names that are related to purpose of the variable

int i = 0; // use short names for local variables, loop indices etc
```

## Data types and sizes (64bit)
1. char, 1 byte
2. short, 2 bytes
3. int, 4 bytes
4. long, 8 bytes
5. pointer, 8 bytes
6. float, 4 bytes
7. double, 8 bytes

- you can add qualifiers for data types
```c
short int sh; // typically int is omitted
char c; // machine dependent, use signed or unsigned
char letter = 'a'; // printable characters are always positive
```

- unsigned is always positive or zero and overflow is %2^n
- signed char is -128 to 127 (two's complement machine)
- unsigned char is 0 to 255

```c
#include <limits.h> // symbolic constants for integers
#include <float.h> // symbolic constants for floating points
```






In ripes, the following environment calls are supported:

|  `a0`  |          `a1`         |     *Name*     |                          *Description*                         |
|:--:|:-------------------:|:------------:|:------------------------------------------------------------:|
| 1  | (integer to print)  | print_int    | Prints the integer located in `a1` as a signed integer         |
| 2  | (ASCII/Unicode value to print) | print_char | Prints the value located in `a1` as an ASCII (Unicode) character | 
| 4  | (pointer to string) | print_string | Prints the null-terminated string located at address in `a1` |
| 10 | x                   | exit         | Halts the simulator                                          |


## Printing to console
```
.data
str: .string "abc"

.text
li a0 1
li a1 42
ecall     # prints "1" to console

li a0 2
ecall     # prints "*" to console (ASCII(42) = '*')

la a1 str
li a0 4
ecall     # Prints "abc" to console
```
For further elaborations on printing in the Ripes simulator, refer to the "Console printing" example which is bundled with the application.

### Stopping the simulator
To stop the Ripes simulator, either use the `ecall` convention as below, or branch to a label that is located at the end of the `.text` segment in the source code.
```
.text
main:
li a0 10
ecall
# The following instructions will not get executed
li a1 1
li a2 1
li a3 1
```
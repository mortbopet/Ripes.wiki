In ripes, the following environment calls are supported:

|  `a0`  |          `a1`         |     *Name*     |                          *Description*                         |
|:--:|:-------------------:|:------------:|:------------------------------------------------------------:|
| 1  | (integer to print)  | print_int    | Prints the integer located in `a1` as a signed integer         |
| 2  | (ASCII/Unicode value to print) | print_char | Prints the value located in `a1` as an ASCII (Unicode) character | 
| 4  | (pointer to string) | print_string | Prints the null-terminated string located at address in `a1` |
| 10 | x                   | exit         | Halts the simulator                                          |


## Examples:

### Printing an integer
```
.data
a: .word 1

.text
main:
li a0 1
lw a1 a
ecall
```

### Printing a string
```
.data
str: .string "abc"

.text
main:
li a0 4
la a1 str
ecall
```

### Stopping the simulator
To stop the Ripes simulator, either use the `ecall` convention as below, or branch to a label that is located at the end of the `.text` segment in the source code.
```
.text
main:
li a0 10
ecall
# these will not get executed
li a1 1
li a2 1
li a3 1
```
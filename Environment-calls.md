In ripes, the following environment calls are supported:

| * `a0` * |          *a1*         |     *Name*     |                          *Description*                         |
|:--:|:-------------------:|:------------:|:------------------------------------------------------------:|
| 1  | (integer to print)  | print_int    | Prints the integer located in a1 as a signed integer         |
| 4  | (pointer to string) | print_string | Prints the null-terminated string located at address in `a1` |
| 10 | x                   | exit         | Halts the simulator                                          |
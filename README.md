Experiment 12: Simple Code Generator
Aim:
To implement a simple code generator.
Code
#include <stdio.h>
Int main() {
 Char a, b, op;
 Printf(“Enter expression (a+b): “);
 Scanf(“ %c%c%c”, &a, &op, &b);
 Printf(“\nAssembly Code:\n”);
 Printf(“MOV R0, %c\n”, a);
 Printf(“%c R0, %c\n”, op==’+’?’ADD’:’SUB’, b);
 Printf(“MOV RESULT, R0\n”);
 Return 0;
}

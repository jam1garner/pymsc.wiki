### Float Math

Floats are, in programming, numbers with decimals. A float could be 3, 5.6, 1e-16, etc. In pymsc we can specify a float by adding an f at the end of our number we push.

    pushInt. 3.14159f #Push PI

but if you try printing that using %i we get 0x40490fd0, so what gives? Well, when we print a float we need to use %f due to how floats are stored. Now that we can print floats, lets try doing math with them.

| Int | Float | Description                  |
|:---:|:-----:|:-----------------------------|
|addi | addf  |Add 2 numbers                 |
|subi | subf  |Subtract 2 numbers            |
|divi | divf  |Divide 1 number from another  |
|multi| multf |Multiply 2 numbers            |
|negi | negf  |Flip sign (3 -> -3, -4 -> 4)  |

[WIP, UNFINISHED, SORRY!]
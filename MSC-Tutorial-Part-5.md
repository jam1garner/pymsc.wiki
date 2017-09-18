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
|negi | negf  |Flip sign (3 => -3, -4 => 4)  |

To convert between floats and ints we can use the commands `floatToInt` and `intToFloat`, both of which are have only 1 parameter which is how far back on the stack to convert. Example:

    pushInt. 6.6f
    pushInt. 10
    pushInt. 5f
    floatToInt 0 #Converts 5f to 5 (integer)
    intToFloat 1 #Converts 10 to 10f
    floatToInt 2 #Converts 6.6f to 6 (integer)

If you want to work with variables quicker when doing math you can use certain operations which will take a value and a variable, do an operation on them and store it back in the variable. Table below

| Int | Float | Parameters     | Description |
|:---:|:-----:|:---------------|:------------|
|i++  | f++   | varType,varNum | adds 1 to variable |
|i--  | f--   | varType,varNum | subtract 1 from variable |
|i+=  |float+=| varType,varNum |  adds X value from stack to variable |
|i-=  |float-=| varType,varNum |  subtracts X value from stack to variable |
|i*=  |float*=| varType,varNum |  multiplies variable by X value from stack |
|i/=  |float/=| varType,varNum |  divides variable by X value from stack |

With these we can more quickly and clearly work with variables.

### Things to try
* Try adding 3 (int) and 7.8 (float) and print the result. What is the difference when you use int math vs float math? (Hint: don't forget to convert first!)
* Try settings localVar0 to 4, increment it by 12 (using i+=), multiply it by 4 (using *=) then dividing by 32 (using /=) and printing localVar0 afterwords.
* Subtract 1 float from another using only pushInt, negf, and addf then print the result.
* `modi` is "modulus" an operation that returns the remainder of 2 numbers divided. Try using this to find the remainder of 5 / 3. Then try doing the same thing using `i%=`, the command that mods a variable similar to how `i/=` divides a variables.
### Logic

Logic in MSC evaluates to either `false` or `true`, which is represented by either a `0` for false or a `1` for true. For example we have the `equals` command. It takes 2 values off of the stack and pushes back whether or not they are equivalent. For example:

    pushInt. 3
    pushInt. 3
    equals.

will result in `1` (`true`) being on the stack and

    pushInt. 4
    pushInt. 3
    equals.

will result in `0` (`false`) being on the stack. In the next tutorial we will be able to use these comparisons to control what code runs and what doesn't.

There are other comparison commands that work the same way, they are `notEquals`, `lessThan`, `lessOrEqual`, `greater`, 
and `greaterOrEqual`. 

We can also use what we call "bitwise operations" to combine these. They take 2 values and return a single value based on their operation.There is also 1 other command for logic which is `not`, it only takes 1 parameter and returns the opposite boolean, so `true` becomes `false` and `false` becomes `true`. 

| A | B | A or B | A and B | A xor B | not A |
|:-:|:-:|:------:|:-------:|:-------:|:-----:|
| 0 | 0 |    0   |    0    |    0    |   1   |
| 0 | 1 |    1   |    0    |    1    |   1   |
| 1 | 0 |    1   |    0    |    1    |   0   |
| 1 | 1 |    1   |    1    |    0    |   0   |

A table of commands

| Operation |           Description         | Command in MSC
|:---------:|:-----------------------------:|:--------------:|
|    or     |    one or the other or both   |      bitOr     |
|    and    |         both are true         |      bitAnd    |
|    xor    | one or the other but not both |      bitXor    | 

With this we can do things like checking if localVar3 is either 1 or 2.

    pushVar. 0, 3
    pushInt. 1
    equals.
    pushVar. 0, 3
    pushInt. 2
    equals.
    bitOr.
    pushInt. "Result: %i"
    printf 2

# Things to Try

* print if localVar0 is 3 and globalVar5 is 0
* print if localVar1 is 2 or localVar2 is 2 but not bothc
* try writing your own logic statement using not, xor and or and see if it works how you expect
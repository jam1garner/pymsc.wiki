### Solution to last problem of part 1

    pushInt. 4
    pushInt. 5
    multi.
    pushInt. 2
    divi.
    pushInt. "4 * 5 / 2 = %i"
    printf 2

### Variables
In MSC we can't just keep all our values on the stack in a convenient place all the time so we use variables to store these values for later. In MSC there are two types of variables, global and local variables. Global Variables are shared by all scripts while Local Variables are only accessible by the specific script. You use the `begin` command to declare variables, this command should always be present at the start of real MSC scripts but it is optional for pymsc emu. The syntax for it is:

    begin [argument count], [variable count]

`Variable count` is the total number of local variables while `argument count` is the number of which is passed in from where this script is called. (For msc emu and for other entry scripts this should always be 0!) For GlobalVariables, they are created from the start.

To access these variables we use the commands `pushVar` and `setVar`. The syntax for both are as follows:

    pushVar. [type], [varnum]
    setVar   [type], [varnum]

Type is either 0 for local or 1 for global. So if I do `pushVar. 0, 3` I am pushing localVar3 and if I do `setVar 1, 2` I am popping a value of the stack and setting globalVar2 equal to that.
    
    begin 0,3
    pushInt. 3
    setVar 0, 0
    pushInt. 43
    setVar 1, 10
    pushVar. 0,0
    pushVar. 1,10
    pushInt. "localVar0 = %i globalVar10 = %i"
    printf 3
    end

In this example script we set 2 variables (1 local, 1 global) and then print them both out. Try running it in pymsc emu to see what the result looks like.

### Things to try:
* Set 3 global variables to the value 4 then add those 3 global variables and print both the variables and the result.
* Create 2 local variables and set them to 2 values, subtract one from the other and print the result.
* Print out a global variable without setting it

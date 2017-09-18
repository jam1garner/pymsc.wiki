# Part 1
### Prerequisites
* Python 3 Installed
* ["Getting started"](https://github.com/jam1garner/pymsc/wiki/Getting-started-with-MSC) page read
* pymsc downloaded

### Loading up emu.py
Once you have everything setup we need to learn how to use emu.py as this is a great learning tool due to allowing quick MSC tests which is useful for trying things as you learn and testing smaller bits of code before testing on console.

Next thing we are going to do is to go into the pymsc folder in command prompt (if you don't know how, google it) and run the command `python emu.py`. If this gives you an error make sure you have python 3 added to path. If it starts up fine, it should look like this: 

![Image](https://i.imgur.com/Q5VRvm5.png)

Once we have that we can type any MSC commands we want, ending with the "end" command, and it will execute! As a first test try running 

    pushInt. "Hello World!"
    printf 1
    end

If all goes well, it should print out "Hello World!"

### Printing things in MSC

MSC features a `printf` command which allows us to print out text. While this isn't functional on console, pymsc emu provides the ability to use it as if it did work. This allows us to show results from our tests. Let's breakdown the example from earlier.

    pushInt. "Hello World!"

One feature of pymsc assembler is you can push strings like this for it to automatically set them up for you and push the reference to said string which is used by printf to print out the text we want.

    printf 1

the syntax for printf is `printf [argument count]`, in this case the argument count is 1 because our only argument is the string itself. However what if you want to print out the result of an operation? Let's look at an example.

    pushInt. 1
    pushInt. 2
    addi.
    pushInt. "1 + 2 = %i"
    printf 2

Now, this may look complicated at first but it is pretty simple once you get used to it. First off we have 

    pushInt. 1
    pushInt. 2
    addi.

This pushes 1 and 2 onto the stack, then runs `addi`, which pops 2 integers off of the stack and pushes the sum of the two back onto the stack.

    pushInt. "1 + 2 = %i"
    printf 2

Here we have a familiar printf with 2 differences, first off our argument count for printf is 2 instead of 1. Our first argument is the string and the second our number (In this case the result of 1+2). The other difference is we use "%i" in our string. This essentially means "insert an integer here". If we run this the result will print out

    1 + 2 = 3

### Things to try:

* Try doing a printf that prints 3 arguments instead
* Try doing a different math problem than 1 + 2 (Some useful commands: multi, divi, subi)
* All math statements get their numbers from the stack and return their result back to the stack, try chaining them together to make `4 * 5 / 2`! This one may be a bit tricky, so the answer for it will be available at the start of the next tutorial.

Once you've tried all of those, move on to part 2.
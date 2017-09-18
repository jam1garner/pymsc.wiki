# syscalls
In MSC we can do a lot, but some things we need native code (what the game is compiled to) to do some of the heavy lifting for us. While as of writing this not all syscalls have been figured out we can still learn a lot about them just from looking at how they work. For this example we will use the random syscall.

    pushInt. 0
    pushInt. 9
    sys. 2, 9
    pushInt. "Random number: %i"
    printf 2

This will print a random number from 0 to 9, including both 0 and 9. This is useful for things such as peach's turnips, villager's turnips, and much more. The syntax for the `sys` command is `sys [argCount], [syscall number]`. The random syscall is 9 and we pass in a range start and range end.

# Shared variable access

[WIP, WILL FINISH LATER SORRY!]
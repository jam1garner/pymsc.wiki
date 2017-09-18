# If statements

An if statement is a statement that takes either `true` or `false` and will decide which code to run based on which input it receives. Example:

    pushInt. 1 #true
    if endOfIf
        pushInt. "The if was run"
        printf 1
    endOfIf:
    pushInt. "This was run"
    printf 1

In this example we use a label called `endOfIf`, a label is indicated by a name followed by a colon. A label is a way of describing a location. Certain commands require you to pass a location, for this we use a label so the assembler knows where we are referring to. In this case we have an `if` which is passed a label, this label is where it jumps if the condition is false. In this case since the condition is `true` we do not jump to the label so we print:

    The if was run
    This was run

If the condition is changed to false it prints

    This was run

Because the second print is outside of the if statement so it will run regardless. This allows us to use logic to decide which move to run, which code to use, etc. 

Now what if we want to have a second option that runs if the first option doesn't?

    pushInt. 0 #false
    if elseBlock
        pushInt. "Was true"
        printf 1
        else endIfElse
    elseBlock:
        pushInt. "Was false"
        printf 1
    endIfElse:
    pushInt. "If/Else blocks over"

One thing you might notice is we now have an else command. What this does is it, no matter what, jumps to a location. We put this inside of our if statement so that it will jump over our else block. This means if we run the if block, it won't run the else block because it will jump over it, but if we run the else block we just continue on.

Result of example if true:

    Was true
    If/Else blocks over

Result of example if false:

    Was false
    If/Else blocks over

### Things to Try:
* A message that only prints if localVar0 equals 5 (Hint: look at the last tutorial if you forgot how to check equality!)
* Print "Greater" if globalVar1 is greater than 20, "Less than" otherwise
* A message that only prints if localVar0 equals 2 and localVar1 does not equal 2. (Hint: remember bitAnd)

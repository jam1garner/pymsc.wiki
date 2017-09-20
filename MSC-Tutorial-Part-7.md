### Assembling pymsc asm
For actual mods you need to be able to actually assemble your pymsc asm into an MSC binary (.mscsb file). There are two ways to get this set up.

1. From disassembly
2. From scratch

---

#### From disassembly

To disassembly use the command 

    python disasm.py [mscsb file]

this will create a folder called "output" that will contain a workspace set up ready to assemble. To assemble it, just do 

    python asm.py 

from within the output folder. This will assemble it and store the binary in test.mscsb

---

#### From scratch

The first step in making a from scratch MSC binary is making the script files. These can be named whatever you want so long as they are text files. Each one should start with a `begin` command and end with an `end` command. Lastly you need a `Scripts` file (no file extension) in the same directory. This is what the assembler uses to know which files are which.


Example contents:

    test_script_1.txt
    :this_other_script.txt
    |saveLocation.mscsb
    
In this example script file we have 2 scripts, one stored in file `test_script_1.txt` and one stored in `this_other_script.txt`. For each MSC binary we can have an "entrypoint", this is the script that runs first while the match is loading and normally sets up various things. This is indicated by a colon `:`, in this case it is `this_other_script.txt`. If no entrypoint is specified the first script listed is used as the entrypoint. 

If we want to save something as a specific name instead of test.mscsb we can add a line to our scripts file that specifies this. It uses a vertical bar `|` to denote that it is the save location. You can have as many as you want (can be used for if you want to export one for every character for example). In this case it will save to `saveLocation.mscsb`.

---

#### Running MSC binaries with emu.py

To run an assembled binary instead of using the text interpreter just pass the path of the mscsb into emu.py. Example:

    python emu.py C:/Smash/MSC-Tests/test.mscsb

Since emulation of syscalls is largely incomplete you won't be able to run entire characters this way, but it will let you test something without typing it in every time and allow for multiple scripts.

---

#### Advanced tips

* Use batch files to making commands easier to run (a zip of batch scripts in included in the download, use "mscHelp" to see a list of commands on the fly) 
* If you're using batch files to run commands you can also add your pymsc folder to PATH to make these commands work anywhere. (The included batch scripts should work for this)
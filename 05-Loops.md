
Following the content in [Software Carpentry 5: Loops](https://swcarpentry.github.io/shell-novice/05-loop.html)

## Purpose of a for loop

A for loop starts with `for`! Easy enough, but what's it for? In a general programming sense, a for loop applies actions to individual elements in a collection, one at a time. A collection can be nearly anything, but in bash it is often a set of files. The actions that are applied are any bash command, and you can use as many commands per-element as you want.

A natural way of developing a for loop:
1. What do you want to accomplish? (these will be the commands)
2. What do you want to apply those commands to? (these will be the collection elements)
3. How can you narrow down to your collection of elements?

### The parts of a for loop in bash

Every for loop has this general structure:
```bash
for <variable_name> in <collection> ; do
    <commands> $<variable_name>
done
```

Note that the `variable_name` above is completely arbitrary; however, it is good to avoid using variable names used by your current environment. How can you tell if a variable name you're considering applies? You can try `echo $variable` and see if it's a system variable or not.

Also, note that when you actually call the variable (use it as a positional argument in a command), you must prefix it with a dollar sign symbol.


### Defining the collection to iterate

There are numerous ways to narrow down a collection of elements to iterate over in a for loop. This is daunting at first, but it allows a lot of creativity.

**List the elements manually**

There may be times where you only need a small set of elements and you can just type them out. After you type the `in` part of the loop, there's no limit to the number of elements you can add, as long as they're separated by a space.

```bash
for number in 1 2 4 8 16 ; do
    echo $number
done
```

**Use wildcards to subset files in your loop**

Realistically, we'll be working with directories full of files we want to process. If the files we want to apply commands to can be narrowed down using wildcards, we can iterate over them with ease.

```bash
for fasta in *.fasta ; do
    echo $fasta
done
```

## Getting creative

The above examples simply use the command `echo` to print the elements to the screen. We can use many commands, just remember that they will all be applied to the first file, then the second file, and so on...

```bash
for fasta in *.fasta ; do
    echo $fasta
    wc -l $fasta
    ls -lh $fasta
    cat $fasta >> combined.fasta
done
```

In the above example, the first fasta file will have its name printed, then the number of lines will be displayed, then the file information will display, then the entire contents of the file will be written to a file called combined.fasta. These commands will then be executed for the second fasta. Once all fasta files have been iterated over, combined.fasta will be a rather large file containing all of the lines from all of the files in the for loop in one place. 

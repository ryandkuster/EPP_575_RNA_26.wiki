
[Loops](https://swcarpentry.github.io/shell-novice/05-loop.html)

## Purpose of a for loop

A for loop starts with `for`! Easy enough, but what's it for? In a general programming sense, a for loop applies actions to individual elements in a collection, one at a time. A collection can be nearly anything, but in bash it is often a set of files. The actions that are applied are any bash command, and you can use as many commands per-element as you want.

A natural way of developing a for loop:
1. What do you want to accomplish? (these will be the commands)
2. What do you want to apply those commands to? (these will be the collection elements)
3. How can you narrow down to your collection of elements?

### The parts of a for loop in bash

Every for loop has this general structure:
```bash
for <variable> in <collection> ; do
    <commands> $<variable>
done
```

Note that the `variable` name above is completely arbitrary; however, it is good to avoid using variable names used by your current environment. How can you tell if a variable name you're considering applies? You can try `echo $variable` and see if it's a system variable or not.

Also note that when you actually call the variable (use it as a positional argument in a command), you must prefix it with a dollar sign symbol.
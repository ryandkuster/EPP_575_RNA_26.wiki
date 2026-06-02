
[Loops](https://swcarpentry.github.io/shell-novice/05-loop.html)

## Basic structure of a for loop

A for loop starts with `for`! Easy enough, but what's it for? In a general programming sense, a for loop applies actions to individual elements in a collection, one at a time. A collection can be nearly anything, but in bash it is often a set of files. The actions that are applied are any bash command, and you can use as many commands per-element as you want.

A general way of developing a for loop:
1. What do you want to accomplish? (these will be the commands)
2. What do you want to apply those commands to? (these will be the collection elements)
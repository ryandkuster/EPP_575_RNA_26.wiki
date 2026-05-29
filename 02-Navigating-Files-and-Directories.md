## Navigating Files and Directories

Following the content in [Software Carpentry 2: Navigating Files and Directories](https://swcarpentry.github.io/shell-novice/02-filedir.html).

The part of the operating system responsible for managing files and directories is called the file system. It organizes our data into files, which hold information, and directories (also called ‘folders’), which hold files or other directories.

Let's investigate some directories and files on our personal computers. Open up your terminal and run the command `pwd` (aka 'print working directory'). 

**Input:**
```
pwd
```
**Output:**
```
/Users/<your_username>
```
Your home directory path may look different from mine. On Linux/Mac, the home directory will be `/home/<username>` with forward slashes. The home directory path on Windows will be `C:\Users\<username>`, separated by backward slashes.

Let's see the contents of our current directory (`/home/<username>`):

```
ls -F
```

The `-F` is an **option** or a **flag**, which tells `ls` to provide additional classifiers to files and directories. 

* Directories will have a trailing `/`
* Links will have a `@`
* Executables (scripts) will have an `*`

Commands like `ls` have many different options users can utilize - depending on your environment, you can either:

1. Pass `--help` to any command

```
ls --help
```

2. Print the manual with `man`:

```
man ls
```
> [!NOTE]
> _If you ever get to a screen like this (called a "pager") you can escape it using the `q` key._

3. Google or AI! (most AI tools are decent to excellent at common bash commands)

You can use `ls` to print a directory's contents without toggling into it. Let's say we want to view the contents of `Desktop`:

```
ls -F Desktop
```

The `shell-lesson-data` directory should be nestled within your home directory. Let's print the contents of `shell-lesson-data` to get a peek at what's in there.

```
ls -F shell-lesson-data
```
Within `shell-lesson-data`, we see a directory called `exercise-data`. Let's toggle into this directory with the command `cd` (aka 'change directory').

```
cd ~/command_line_practice/shell-lesson-data/exercise-data
```

You can go back directories by using `..` (which denotes the **parent** directory):

Use `pwd` to check current directory. Go back one directory:
```
cd ..
```

Go back two directories:
```
cd ../..
```

Instead of using the `..` notation, we can also use relative (partial) and absolute (full) paths. Let's say we want to `cd` into the `alkanes` directory (a sub-directory of `exercise-data`)

Relative path (starting point is the current directory `Desktop`):
```
cd ~/command_line_practice/shell-lesson-data/exercise-data/alkanes
```

Absolute path (entire path from the root directory, indicated by a leading slash):
```
cd /Users/<username>/command_line_practice/shell-lesson-data/exercise-data/alkanes
```

### Shortcuts

If you want to change into your home directory, you can use a `~`:
```
cd ~
```

If you want to change to the root directory (the directory that holds everything), you can use `/`:
```
cd /
```

### Organizing files

Change back to the `shell-lesson-data` directory (use `pwd` to verify). Let's use `ls` to view the `north-pacific-gyre` directory.

```
ls -F north-pacific-gyre
```

We see that this directory contains a bunch of text files, many of which are sample names that all start with 'NENE'. 

---

## Cheat sheet of all commands:

This cheat sheet summarizes the Bash commands and command patterns shown in Software Carpentry’s **“Navigating Files and Directories”** lesson.[doc1]

> Source: https://swcarpentry.github.io/shell-novice/02-filedir.html [doc1]
> 
> Scope: commands and shell patterns demonstrated on the page, including a few examples that are intentionally invalid or illustrative.[doc1]


## Core commands

| Command | What it does | Notes |
|---|---|---|
| `pwd` | Prints the current working directory.[doc1] | Example output on the page is `/Users/nelle`.[doc1] |
| `ls` | Lists files and directories in the current directory.[doc1] | With no argument, it lists the current working directory.[doc1] |
| `cd [path]` | Changes the current working directory.[doc1] | The lesson uses it to move through nested folders.[doc1] |
| `cd` | Returns you to your home directory when used without an argument.[doc1] | Useful when you get lost in the filesystem.[doc1] |
| `clear -x` | Clears the terminal while preserving scrollback in some Bash configurations.[doc1] | The lesson also mentions `Control-L` as a keyboard shortcut, but `clear -x` is the shell command.[doc1] |

## Help and documentation commands

| Command | What it does | Notes |
|---|---|---|
| `ls --help` | Shows help text for `ls` on systems that support `--help`.[doc1] | The page notes this is commonly available on Linux and Git Bash.[doc1] |
| `man ls` | Opens the manual page for `ls`.[doc1] | The page notes this is commonly available on Linux and macOS.[doc1] |
| `help cd` | Shows help for the Bash built-in `cd` command.[doc1] | Recommended when `man cd` does not work because `cd` is a shell built-in.[doc1] |

## `ls` options and examples from the lesson

| Command | What it does | Notes |
|---|---|---|
| `ls -F` | Adds classification markers such as `/` for directories, `@` for links, and `*` for executables.[doc1] | Helps distinguish file types at a glance.[doc1] |
| `ls -l` | Uses long listing format with more detail, such as file size and modification time.[doc1] | Introduced in a challenge question.[doc1] |
| `ls -lh` | Uses long listing format with human-readable file sizes when `-l` and `-h` are used together.[doc1] | The lesson explains that combining `-l` and `-h` makes sizes easier to read.[doc1] |
| `ls -t` | Sorts items by time of last change instead of alphabetically.[doc1] | Often useful for recent edits.[doc1] |
| `ls -r` | Reverses the sort order.[doc1] | Can be combined with other options such as `-t`.[doc1] |
| `ls -rt` | Shows the most recently changed file last.[doc1] | Explicitly described in the lesson.[doc1] |
| `ls -a` | Shows hidden entries, including names starting with `.`.[doc1] | Used to reveal `.` and `..`.[doc1] |
| `ls -F -a` | Shows classified output and hidden entries together.[doc1] | The lesson uses this exact form.[doc1] |
| `ls -Fa` | Combined short-option form of `ls -F -a`.[doc1] | The lesson states these are equivalent.[doc1] |
| `ls -s exercise-data` | Displays allocated size in blocks alongside names.[doc1] | The page notes block sizes can vary by operating system.[doc1] |
| `ls -S exercise-data` | Sorts files and directories by size.[doc1] | Used to show that capitalization matters.[doc1] |
| `ls -r -F` | Lists items in reverse order with classification markers.[doc1] | Used in a challenge example.[doc1] |
| `ls -r -F /Users/backup` | Same as above, but using an absolute path.[doc1] | Also used in a challenge example.[doc1] |
| `ls -F /` | Lists the root directory with classification markers.[doc1] | Used to explain command syntax with command + option + argument.[doc1] |

## Listing specific locations

| Command | What it does | Notes |
|---|---|---|
| `ls -F Desktop` | Lists the contents of `Desktop`.[doc1] | The lesson assumes `Desktop` exists in the current home directory.[doc1] |
| `ls -F Desktop/shell-lesson-data` | Lists the contents of the lesson directory on the Desktop.[doc1] | Example output includes `exercise-data/` and `north-pacific-gyre/`.[doc1] |
| `ls -F ../backup` | Lists a directory one level above the current location.[doc1] | Used in a relative-path challenge.[doc1] |
| `ls north-pacific-gyre/` | Lists the contents of `north-pacific-gyre/`.[doc1] | Shown in the tab-completion example.[doc1] |
| `ls nor` | Starter text used before pressing `Tab` to auto-complete `north-pacific-gyre/`.[doc1] | This is included because it appears in the lesson’s tab-completion walkthrough.[doc1] |
| `ls north-pacific-gyre/goo` | Starter text used before `Tab` completes matching filenames beginning with `goo`.[doc1] | The lesson mentions matches such as `goodiff.sh` and `goostats.sh`.[doc1] |

## `cd` examples and path shortcuts

| Command | What it does | Notes |
|---|---|---|
| `cd Desktop` | Moves into the `Desktop` directory.[doc1] | Used as part of a step-by-step navigation example.[doc1] |
| `cd shell-lesson-data` | Moves into `shell-lesson-data` if it is inside the current directory.[doc1] | The lesson also shows an example where this fails because the current location is wrong.[doc1] |
| `cd exercise-data` | Moves into the `exercise-data` subdirectory.[doc1] | Used in the example path sequence.[doc1] |
| `cd ..` | Moves up one directory to the parent directory.[doc1] | `..` means “the directory containing this one.”[doc1] |
| `cd Desktop/shell-lesson-data/exercise-data` | Moves to a nested directory using a relative path in one command.[doc1] | Demonstrates a relative path from the home directory.[doc1] |
| `cd /Users/nelle/Desktop/shell-lesson-data` | Moves to a directory using an absolute path.[doc1] | The leading `/` means “start from the root directory.”[doc1] |
| `cd ~/Desktop/shell-lesson-data` | Uses `~` as a shortcut for the current user’s home directory.[doc1] | The lesson explains that `~` only works at the start of a path.[doc1] |
| `cd exercise-data/creatures` | Moves into a nested directory using a relative path.[doc1] | Used just before demonstrating `cd -`.[doc1] |
| `cd -` | Returns to the previous directory.[doc1] | Running it twice toggles between two locations.[doc1] |
| `cd .` | Stays in the current directory because `.` means “the current directory.”[doc1] | Appears in a challenge question.[doc1] |
| `cd /` | Moves to the root directory.[doc1] | Appears in a challenge question as a path that is **not** the home directory.[doc1] |
| `cd /home/nelle` | Illustrative challenge example.[doc1] | The lesson marks this as incorrect for the example system because the home path shown is `/Users/nelle`.[doc1] |
| `cd ../..` | Moves up two directory levels.[doc1] | Appears in a challenge question.[doc1] |
| `cd ~` | Moves to the current user’s home directory.[doc1] | Accepted as correct in the challenge question.[doc1] |
| `cd home` | Attempts to move into a subdirectory named `home` in the current directory.[doc1] | The lesson marks this as incorrect for getting to the user’s home directory.[doc1] |
| `cd ~/data/..` | Uses a path that resolves back to the home directory.[doc1] | The lesson calls this correct but unnecessarily complicated.[doc1] |

## Illustrative error or edge-case examples

| Command | Why it appears | Notes |
|---|---|---|
| `ls -j` | Demonstrates what happens when you use an unsupported option.[doc1] | The lesson shows `ls` reporting an invalid option and suggesting `ls --help`.[doc1] |
| `cd shell-lesson-data` | Demonstrates a “No such file or directory” error when the target is not a subdirectory of the current location.[doc1] | The failing example occurs while the user is inside `exercise-data`.[doc1] |

## Special path symbols used in the lesson

| Symbol / Pattern | Meaning | Notes |
|---|---|---|
| `/` | The root directory of the filesystem.[doc1] | A leading `/` starts an absolute path.[doc1] |
| `.` | The current working directory.[doc1] | Shown when hidden entries are listed.[doc1] |
| `..` | The parent directory.[doc1] | Used with `cd ..` to move up one level.[doc1] |
| `~` | The current user’s home directory when used at the start of a path.[doc1] | Example: `~/Desktop/shell-lesson-data`.[doc1] |
| `-` | The previous directory when used with `cd -`.[doc1] | Useful for toggling between two locations.[doc1] |

## Quick student takeaways

| Pattern | Meaning |
|---|---|
| `command [options] [arguments]` | Commands can take options and arguments, and each part is separated by spaces.[doc1] |
| `ls [path]` | Lists a specific file or directory, or the current directory if no path is given.[doc1] |
| `cd [path]` | Changes the current working directory.[doc1] |
| relative path | Starts from your current location.[doc1] |
| absolute path | Starts from the root directory and begins with `/`.[doc1] |

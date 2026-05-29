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

## Core commands

| Command | What it does | Notes |
|---|---|---|
| `pwd` | Prints the current working directory. | Example output on the page is `/Users/nelle`. |
| `ls` | Lists files and directories in the current directory. | With no argument, it lists the current working directory. |
| `cd [path]` | Changes the current working directory. | The lesson uses it to move through nested folders. |
| `cd` | Returns you to your home directory when used without an argument. | Useful when you get lost in the filesystem. |
| `clear` | Clears the terminal screen. | The lesson mentions using `clear` to reduce clutter. |
| `clear -x` | Clears the terminal while preserving scrollback in some Bash configurations. | This was included in the earlier version; behavior can vary by terminal. |

## Help and documentation commands

| Command | What it does | Notes |
|---|---|---|
| `ls --help` | Shows help text for `ls` on systems that support `--help`. | Commonly available on Linux and Git Bash. |
| `man ls` | Opens the manual page for `ls`. | Commonly available on Linux and macOS. |
| `help cd` | Shows help for the Bash built-in `cd` command. | Useful because `cd` is a shell built-in. |

## `ls` options and examples from the lesson

| Command | What it does | Notes |
|---|---|---|
| `ls -F` | Adds classification markers such as `/` for directories, `@` for links, and `*` for executables. | Helps distinguish file types at a glance. |
| `ls -l` | Uses long listing format with more detail, such as file size and modification time. | Introduced in a challenge question. |
| `ls -lh` | Uses long listing format with human-readable file sizes. | Combines `-l` and `-h`. |
| `ls -t` | Sorts items by time of last change instead of alphabetically. | Useful for recent edits. |
| `ls -r` | Reverses the sort order. | Can be combined with other options such as `-t`. |
| `ls -rt` | Shows the most recently changed file last. | Explicitly described in the lesson. |
| `ls -a` | Shows hidden entries, including names starting with `.`. | Used to reveal `.` and `..`. |
| `ls -F -a` | Shows classified output and hidden entries together. | Used in the lesson. |
| `ls -Fa` | Combined short-option form of `ls -F -a`. | Equivalent to `ls -F -a`. |
| `ls -s Desktop/shell-lesson-data/data` | Displays allocated size in blocks alongside names. | Used to show lowercase `-s`. |
| `ls -S Desktop/shell-lesson-data/data` | Sorts files and directories by size. | Used to show uppercase `-S`. |
| `ls -r -F` | Lists items in reverse order with classification markers. | Used in a challenge example. |
| `ls -r -F /Users/backup` | Same as above, but using an absolute path. | Also used in a challenge example. |
| `ls -F /` | Lists the root directory with classification markers. | Used to explain command syntax. |
| `ls -j` | Demonstrates what happens when you use an unsupported option. | Intentionally invalid example from the lesson. |

## Listing specific locations

| Command | What it does | Notes |
|---|---|---|
| `ls -F Desktop` | Lists the contents of `Desktop`. | Assumes `Desktop` exists in the current home directory. |
| `ls -F ../backup` | Lists a directory one level above the current location. | Used in a relative-path challenge. |
| `ls north-pacific-gyre/` | Lists the contents of `north-pacific-gyre/`. | Shown after tab completion. |
| `ls north-pacific-gyre/2012-07-03/` | Lists the contents of that nested directory. | Used in the tab-completion section. |

## `cd` examples and path shortcuts

| Command | What it does | Notes |
|---|---|---|
| `cd data` | Moves into the `data` subdirectory. | Used in the example path sequence. |
| `cd ..` | Moves up one directory to the parent directory. | `..` means “the directory containing this one.” |
| `cd ~/Desktop/shell-lesson-data` | Uses `~` as a shortcut for the current user’s home directory. | `~` only works at the start of a path. |
| `cd -` | Returns to the previous directory. | Running it twice toggles between two locations. |
| `cd .` | Stays in the current directory because `.` means “the current directory.” | Appears in a challenge question. |
| `cd /` | Moves to the root directory. | Appears in a challenge question as a path that is not the home directory. |
| `cd ../..` | Moves up two directory levels. | Appears in a challenge question. |
| `cd ~` | Moves to the current user’s home directory. | Accepted as correct in the challenge question. |

## Special path symbols used in the lesson

| Symbol / Pattern | Meaning | Notes |
|---|---|---|
| `/` | The root directory of the filesystem. | A leading `/` starts an absolute path. |
| `.` | The current working directory. | Shown when hidden entries are listed. |
| `..` | The parent directory. | Used with `cd ..` to move up one level. |
| `~` | The current user’s home directory. | Only works at the start of a path. |
| `-` | The previous working directory when used with `cd -`. | Useful for toggling between two locations. |

## General command syntax examples

| Pattern | Meaning | Example |
|---|---|---|
| `command` | Run a command with no options or arguments. | `ls` |
| `command option` | Run a command with an option that changes behavior. | `ls -F` |
| `command argument` | Run a command on a specific target. | `cd Desktop` |
| `command option argument` | Run a command with both an option and a target. | `ls -F /` |
| `command multiple-options` | Combine short options in one command. | `ls -Fa` |

## Quick student notes

| Topic | Reminder |
|---|---|
| Relative path | Starts from your current location, like `Desktop/shell-lesson-data/data`. |
| Absolute path | Starts from the root, like `/Users/nelle/Desktop/shell-lesson-data`. |
| Hidden files | Use `ls -a` to show entries like `.` and `..`. |
| Help | Try `ls --help`, `man ls`, or `help cd`. |
| Tab completion | Type part of a file or directory name and press `Tab` to auto-complete it. |

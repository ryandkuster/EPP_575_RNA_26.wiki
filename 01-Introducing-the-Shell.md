# Introducing the Shell

## A quick introduction to the workshop along with many things Linux / Shell / Computational

Following the content in [Software Carpentry 1: Introducing the Shell](https://swcarpentry.github.io/shell-novice/01-intro.html).
## Getting started with command line:

Let's begin by making sure everyone has a working terminal instance.

Use Open OnDemand:

https://login2.isaac.utk.edu/pun/sys/dashboard
> [!NOTE]
> _You'll need to authenticate here._

Click on Open OnDemand:

<img width="338" height="354" alt="Screenshot 2026-05-28 at 11 00 43 AM" src="https://github.com/user-attachments/assets/8f2cd22b-7af7-4427-8e22-fedc899a6f16" />


Then go to the "Clusters" menu:

<img width="914" height="222" alt="Screenshot 2026-05-29 at 11 09 17 AM" src="https://github.com/user-attachments/assets/29737b20-70e8-4552-9f07-c7dbb0a301ea" />

You now have a browser-based instance of the ISAAC-NG cluster!

## Setting up your directory for this course

It's jumping ahead a bit to some later commands, but don't worry, we'll be going over all of these commands in depth soon! For now, we'll change to a directory of our choice for this workshop. If you're not sure where to store things, your $HOME directory is a fine place for now.

You can get to your home directory by typing any of the following:

```bash
cd
cd ~
cd $HOME
```

...then download and unzip the dataset we'll be using for this workshop:

```bash
mkdir command_line_practice
cd command_line_practice
wget https://swcarpentry.github.io/shell-novice/data/shell-lesson-data.zip
unzip shell-lesson-data.zip
git clone https://github.com/ryandkuster/EPP_575_RNA_26.git
```

# Nifty way to view directory structure using the `tree` command:

```bash
cp /lustre/isaac24/proj/UTK0386/src/scripts/tree.sh ~
cd
bash ~/tree.sh command_line_practice/ 3
```

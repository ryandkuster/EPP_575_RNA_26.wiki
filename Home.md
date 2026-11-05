## Welcome to the EPP 575 wiki!

### Agenda

- 💻 [[Day 1]] - Wednesday, June 3
- 💻 [[Day 2]] - Thursday, June 4
- 🧬 [[Day 3]] - Friday, June 5
- 🧬 [[Day 4]] - Monday, June 8
- 🧬 [[Day 5]] - Tuesday, June 9
- 🧬 [[Day 6]] - Wednesday, June 10


💻 - intro to command line  
🧬 - intro to RNASeq

### Before the workshop begins, please check out:

[[Getting started with UTIA Computing Resources]]

[[Installing relevant R, RStudio (posit), and R packages]] (optional)

### The directory we are using on ISAAC-NG:
```
/lustre/isaac24/proj/UTK0505
```

### Final project information:

[[Final Project]]

### Open OnDemand:

https://login2.isaac.utk.edu/pun/sys/dashboard


Create a variable called `RNA' that points to your working directory for the labs:
```bash
echo 'export RNA=/lustre/isaac24/proj/UTK0505/${USER}/rna_analysis' >> ~/.bashrc
source ~/.bashrc
mkdir -p $RNA
cd $RNA
```

### The data used for the RNA-Seq analyses

[CPK28-NLP7 module integrates cold-induced Ca2+ signal and transcriptional reprogramming in Arabidopsis](https://www.science.org/doi/full/10.1126/sciadv.abn7901)

[Raw data on NCBI](https://www.ncbi.nlm.nih.gov/sra/?term=PRJNA815365)

[Raw data on ENA](https://www.ebi.ac.uk/ena/browser/view/PRJNA815365)

[TAIR10 Reference genome](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_000001735.4/)


### Other useful links!
[Link to Software Carpentry](https://swcarpentry.github.io/shell-novice/)

[[Requesting resources with salloc]]

[[Most Commonly Used Commands]]

[HPC Resources wiki](https://github.com/ryandkuster/HPC_resources)

[[Editing files with nano]]

[[Running jobs in the background with tmux]]

[Helpful bash commands](https://github.com/ryandkuster/HPC_resources/wiki/Bash-commands-you-can't-live-without)


### Modifying ~/.bashrc

Add the following line to your ~/.bashrc file, save, then run `source ~/.bashrc`.

```bash
PS1='\n\[\e[95m\]${PATH_INDEX_LINE}\[\e[0m\]\n\[\e[32m\]$PWD\[\e[0m\]\n\[\e[36m\]\u@\h \[\e[39m\]\$ '
```

# Lab 01: Tour of ISAAC-NG

For the easiest and most consistent shell behavior for this workshop, we'll be using Open OnDemand to start up a browser-based terminal.



Go to https://oit.utk.edu/hpsc/ and click the `Open OnDemand` button on the left side of the page.

<img width="287" alt="Screenshot 2025-05-22 at 12 24 02 PM" src="https://github.com/user-attachments/assets/3fd6d1b8-3eb0-48b1-a9a8-4b9df9bf2287" />

Then click on the `Clusters` drop-down button and select `>_ISAAC Shell Access`.

<img width="811" alt="Screenshot 2025-05-22 at 12 28 00 PM" src="https://github.com/user-attachments/assets/f1cdd66e-ed4b-4965-95f2-86181d5f4e15" />

After a few moments, you'll be logged in to the `login node`, which should appear as your command prompt:

<img width="180" alt="Screenshot 2025-05-22 at 12 30 03 PM" src="https://github.com/user-attachments/assets/07a7d47e-082f-409d-83af-e54e13740bd3" />

<details>
  <summary>To log in via ssh</summary>
  
```
ssh <your_username>@login.isaac.utk.edu
```

</details>


## Check the raw data

All raw data will be located in `/lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/raw`.

To confirm, run:

```
ls /lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/raw
```

❓ You should see a metadata.txt file and 12 gzipped fastq files. Does that mean we have 12 samples?

<details>
  <summary>Answer</summary>
  
  Because these are paired-end reads, there are 6 samples.
  (3 replicates x 2 timepoints)

</details>

You can also see our reference files from NCBI.

```
ls -lh /lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/reference
```

Of note are the following files:
- GCA_000001735.2_TAIR10.1_genomic.fna (our reference genome)
- genomic_modified.gff (our annotation file)
- protein.faa (protein coding sequences extracted from our fasta file)
- cds_from_genomic.fna (CDS sequences extracted from the fasta file)


## Set up analysis directory

```bash
echo 'export RNA=/lustre/isaac24/proj/UTK0505/${USER}/rna_analysis' >> ~/.bashrc
source ~/.bashrc
mkdir -p $RNA
cd $RNA
```
> [!NOTE]
> _Confirm that typing `pwd` returns /lustre/isaac24/proj/UTK0505/${USER}/rna_analysis_

```bash
mkdir 01_tour
cd 01_tour
```

## Run an interactive session

It is bad practice to run anything CPU or memory intensive on the login node, so always check your prompt! We can actually use the SLURM scheduler command `srun` to request resources, which lets us have an interactive experience instead of sending jobs to the background.

There is a script called `srun.sh` located at `/lustre/isaac24/proj/UTK0505/module4_rnaseq_data/src/scripts/srun.sh` with the following content:
```
#!/usr/bin/env bash

srun --account acf-utk0011 \
     --partition=short \
     --qos=short \
     --nodes=1 \
     --cpus-per-task=10 \
     --mem=10G \
     --time=0-3:00:00 \
     --pty /bin/bash
```
> [!NOTE]
> _This command requests 10 CPUs and 10G ram on the short partition for 3 hours_


To run the script from within your 01_tour directory:
```
cp /lustre/isaac24/proj/UTK0505/module4_rnaseq_data/src/scripts/srun.sh .
bash srun.sh
```

After a few moments you should have access to an interactive node.

Your shell prompt should no longer read `login1` or `login2`, and should now show your node name. You are also automatically in your home directory, so be sure to change to where you'd like to be.

To leave the shell, simply type the command `exit` and hit enter.

## See available tools on ISAAC-NG using module

ISAAC-NG comes with many pre-compiled, installed software you can run right away. To see a list of the software, run the following command:

```bash
module avail
```

If you want to see if a specific tool is available, try:

```bash
module avail star
```

...and it will search for the tool name.

Try loading star, checking the version, then unloading star using the following:

```bash
module load star/2.7.6a
STAR --version
module unload star/2.7.6a
```


Note that sometimes tools will have multiple versions. ALWAYS check which version you are using and look at the software github or development page to see if you're using the latest version.

For example:
```bash
module avail samtools
```

yields:

```
----------------------------------------------- /sw/isaac/modulefiles ------------------------------------------------
samtools/1.14  samtools/1.16.1-gcc 
```
> [!NOTE]
> _These are not up to date_

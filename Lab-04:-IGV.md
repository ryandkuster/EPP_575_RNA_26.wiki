After running an alignment tool, you may be interested in visualizing how your reads align with your genome of interest. A popular tool for this job is Broad Institute's [Interactive Genome Viewer (IGV)](https://software.broadinstitute.org/software/igv/), a Java-based desktop application for viewing large, integrated genomics datasets. IGV supports a wide variety of data types, including the results of STAR Alignment. This Lab will teach you how to download IGV, how to load your data into IGV, and how to use IGV.

To get the pre-indexed files, you can copy files from the `completed` directory:

```bash
cd $RNA
mkdir -p 04_igv
cd 04_igv

ln -s /lustre/isaac24/proj/UTK0505/module4_rnaseq_data/completed/04_igv/* .
```

https://igv.org/app/

# Step 1: Index BAM files

IGV requires that any BAM files loaded into IGV must be sorted and indexed. You have already completed the first step, by outputting sorted BAM files with STAR, so we will focus on indexing a file.

A BAM Index file, or BAI for short, is an external table of contents for its respective BAM file. This file contains no actual sequence data, instead containing the chromosome names for your organism of interest. On its own, a BAI file is useless, but with a corresponding BAM file, it allows programs to jump to a specific point in the BAM file without having to go through every other sequence in the file.

```
cd $RNA
mkdir -p 04_igv
cd 04_igv
ln -s ../03_mapping_star/Col_*h_rep1.Aligned.sortedByCoord.out.bam .
ln -s /lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/reference/GCA_000001735.2_TAIR10.1_genomic.fna .
ln -s /lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/reference/genomic_modified.gff .
```

The following steps will limit the bam file to chromosome **CP002687.1** in Arabidopsis, then produce an index file so we can view in IGV.

To subset/index our bam files and reference, run the following command:

```
module load samtools/1.16.1-gcc

samtools index Col_0h_rep1.Aligned.sortedByCoord.out.bam
samtools index Col_3h_rep1.Aligned.sortedByCoord.out.bam

samtools view -b Col_0h_rep1.Aligned.sortedByCoord.out.bam CP002687.1 > Col_0h_rep1_CP002687.1.bam
samtools view -b Col_3h_rep1.Aligned.sortedByCoord.out.bam CP002687.1 > Col_3h_rep1_CP002687.1.bam

samtools index Col_0h_rep1_CP002687.1.bam
samtools index Col_3h_rep1_CP002687.1.bam

samtools faidx GCA_000001735.2_TAIR10.1_genomic.fna
```

> [!NOTE]
> _In order to subset our bams to a single chromosome, we have to index them. After subsetting we have to index again to view in IGV._

This process takes only a minute or two. You will only get a message if there are any errors, so the job will simply stop running if everything runs smoothly.

# Step 2: Copy files locally

⚠️ In order to catch up with our previous exercises, please go to [Open OnDemand](http://login.isaac.tennessee.edu/) or scp (secure copy) these pre-indexed files to your device:


/lustre/isaac24/proj/UTK0505/module4_rnaseq_data/completed/04_igv


<img width="1115" alt="Screenshot 2025-05-23 at 9 22 38 AM" src="https://github.com/user-attachments/assets/f19134c7-3e40-4d3b-b417-194c17d472b6" />

> [!NOTE]
> _This may take 5+ minutes to fully download._

<details>
  <summary>Copy files using scp</summary>
  
```
scp -r <your_username>@dtn2.isaac.utk.edu:/lustre/isaac24/proj/UTK0505/module4_rnaseq_data/completed/04_igv .
```

if this creates a port error, try:

```
scp -r <your_username>@dtn2.isaac.utk.edu:/lustre/isaac24/proj/UTK0505/module4_rnaseq_data/completed/04_igv .
```

⚠️ If you're on a mac, you may receive a `no matches found` error, which means you'll need to put an escape character (`\` backslash) before wildcards (`*` asterisk) for the command to work.

</details>


# Step 3: Load Data Onto IGV


Go to IGV's [web browser app](https://igv.org/app). While a downloadable version is available, we prefer using this version to avoid OS errors and installation.

## Loading a Genome Sequence

IGV allows you to load a new genome onto IGV: go to _Genomes > Local File ..._, and select your genome Fasta file and .fai files used as the reference.

## Loading Genome

<img width="194" alt="Screenshot 2025-05-23 at 9 25 40 AM" src="https://github.com/user-attachments/assets/1d6b9c9d-28cc-4a30-b840-2f84342be554" />

Be sure to select the .fna and .fai files.

<img width="385" alt="Screenshot 2025-05-23 at 9 29 28 AM" src="https://github.com/user-attachments/assets/45b2eec5-0d36-45aa-bdc4-60f0231eb8d8" />


## Loading BAM Files and Genome Annotation

Go to _Tracks > Local File ..._ and select one or more BAM (and .bai) files to load onto IGV. This will add two tracks for each BAM file - a Coverage track that shows how many reads, in total, cover a given base in the genome, and an Alignment track that shows each read in relation to the reference genome.

<img width="277" alt="Screenshot 2025-05-23 at 9 32 54 AM" src="https://github.com/user-attachments/assets/b3d97447-40c5-4349-b257-a5eb41a45a43" />

Select both bams and their index files.

<img width="299" alt="Screenshot 2025-05-23 at 9 33 16 AM" src="https://github.com/user-attachments/assets/7e0f0e58-048b-4f56-857f-5bdaa27ef3e6" />

Finally, load the gff file as a track so we can see where gene annotations are located.

## Navigating IGV

First, we'll want to focus on chromosome CP002687.1, which we can select along the top toolbar:

<img width="303" alt="Screenshot 2025-05-23 at 9 37 02 AM" src="https://github.com/user-attachments/assets/35f0a3be-d08a-4400-8a94-4375e1b8e27a" />

To zoom into a chromosome, you can use the zoom slider on the top right corner of IGV, the `+` or `-` keys on your computer, or click and drag on the genome ruler to select an area of interest.

You can also search for specific regions, for example, to search for NLP7 expression, you can search in this window:
```
CP002687.1:12,472,745-12,490,832
```

<img width="536" alt="Screenshot 2025-05-23 at 9 49 36 AM" src="https://github.com/user-attachments/assets/8e3891e2-2175-462d-93a8-fccb0740dc72" />


To look at the DREB family of genes, look at this range:
```
CP002687.1:13,007,577-13,029,833
```

You may also want to adjust the scale of the bam alignments. To do so, click on `Select Tracks` along the top...

<img width="551" alt="Screenshot 2025-05-23 at 9 50 41 AM" src="https://github.com/user-attachments/assets/6bbea525-e102-451b-87c3-7783267f06b3" />

...then choose both bam tracks:

<img width="252" alt="Screenshot 2025-05-23 at 9 51 35 AM" src="https://github.com/user-attachments/assets/23d79c2b-9896-4045-93ed-84012c8cf025" />

Then use the gear icon on the right to set data range so both images have the same scale.

<img width="274" alt="Screenshot 2025-05-23 at 9 52 05 AM" src="https://github.com/user-attachments/assets/123ca712-633b-4f32-9389-d6e113680d4e" />

**What do you see?**

## Saving and Loading Sessions

To save your current IGV session, which will include all alignment and annotation files loaded, go to _Session > Save ..._. To load it, simply go to _Session > Local File..._ and select that session.

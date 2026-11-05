# Setup

## ISAAC-NG option (recommended)

Open up the [Open OnDemand](https://login1.isaac.utk.edu/pun/sys/dashboard#) page again, then navigate to the "Interactive Apps" and click on `RStudio Server 2026`.

<img width="997" height="352" alt="Screenshot 2026-06-08 at 1 17 53 PM" src="https://github.com/user-attachments/assets/deb1946f-d41a-47c2-91eb-6fd39a2fccae" />

You'll then be prompted to select the appropriate partition, qos, cpus, and memory. Go ahead and use the `short` partition and qos for now. 3G memory and 12 cpus should be appropriate.

<img width="751" height="1213" alt="Screenshot 2026-06-08 at 1 20 54 PM" src="https://github.com/user-attachments/assets/c820f129-7393-4f91-a6cf-1833234d02c4" />

Then scroll down and click on `Launch`.

<img width="474" height="67" alt="Screenshot 2026-06-08 at 1 21 31 PM" src="https://github.com/user-attachments/assets/25640a7b-af59-41dc-81a9-294ab24161ce" />

After a few moments, the resource will become available, just like our previous `srun` jobs. Click on `Connect to RStudio Server`:

<img width="693" height="337" alt="Screenshot 2026-06-08 at 1 22 50 PM" src="https://github.com/user-attachments/assets/d9abe082-7a7e-4d9e-be37-65c406366010" />

## Local route (optional, but useful in the future)

If using ISAAC-NG, skip to the next section below.

If you decide to run this locally on your laptop using RStudio, you need to have the R packages installed, there is an install guide to do that [here](https://github.com/ryandkuster/EPP_575_RNA_26/wiki/Installing-relevant-R%2C-RStudio-%28posit%29%2C-and-R-packages).

The R script ([salmon_deseq.R](https://github.com/ryandkuster/EPP_575_RNA_26/blob/main/data/R_materials/salmon_deseq.R)) for this lab can be found at [this link](https://github.com/ryandkuster/EPP_575_RNA_26/tree/main/data/R_materials), and you might already have it downloaded from our previous exercises.

If you don't already have the github data downloaded:

```
git clone https://github.com/ryandkuster/EPP_575_RNA_26.git
```

You'll need your count file from the featureCounts step. Use Open OnDemand or `scp` to copy it to your local device:

/lustre/isaac24/proj/UTK0505/<your_folder>/rna_analysis/05_count/combined.counts.txt

*or*

/lustre/isaac24/proj/UTK0505/module4_rnaseq_data/completed/05_counts/combined.counts.txt

```
scp <your_netid>@dtn2.isaac.utk.edu:/lustre/isaac24/proj/UTK0505/<your_folder>/rna_analysis/05_count/combined.counts.txt .
```

if you don't have the file, you can grab it from the `completed` directory:
```
scp <your_netid>@dtn2.isaac.utk.edu:/lustre/isaac24/proj/UTK0505/module4_rnaseq_data/completed/05_count/combined.counts.txt .
```

## RStudio setup

You'll want to first open a new R Script file from the menu `File > New File > R Script`:

<img width="618" height="124" alt="Screenshot 2026-06-08 at 1 25 59 PM" src="https://github.com/user-attachments/assets/2301afe8-b659-4761-8e0e-01ff2bb947d2" />


Go ahead and copy the contents of the RScript below into your new R Script file.

Wherever you end up copying the counts file, you'll need to modify the path to this folder in the R script in the following line to reflect where on your computer the files are located:

```
setwd("/lustre/isaac24/proj/UTK0505/$USER/rna_analysis/05_count")
```

> [!NOTE]
> _Replace "$USER" with your actual netid._

The R script `DESeq_STAR.R` which can be found in EPP_575_RNA/data/R_materials/DESeq_STAR.R or you can just copy the text from the text below and open a new Rscript in RStudio with this information.

### DESeq_STAR.R file contents

```r
# Manually tell RStudio Server where to find the pre-installed R Packages
.libPaths(c("/lustre/isaac24/proj/UTK0505/module4_rnaseq_data/R"))

# Load up the packages
library(tidyverse)
library(tximport)
library(GenomicFeatures)
library(txdbmaker)
library(pheatmap)
library(DESeq2)
library(apeglm)
library(EnhancedVolcano)
library(ggpubr)

# create a workding directory
setwd(paste0("/lustre/isaac24/proj/UTK0505/", Sys.getenv("USER"), "rna_analysis/05_count"))


################################################################################
# load counts, metadata, and create deseq objects
################################################################################
# load the featureCounts table
fc <- read.table("combined.counts.txt", header = TRUE, row.names = 1, comment.char = "#")

# get the sample columns only (row names are genes)
count_matrix <- fc[, 6:ncol(fc)]

# clean up the column names to be more tidy
colnames(count_matrix) <- gsub("\\.Aligned.sortedByCoord.out.bam$", "", colnames(count_matrix))

# load up the metadata
samples <- read_csv("/lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/star_data.csv")

# narrow down to those samples in our featurecounts matrix
samples <- samples[samples$sample_id %in% colnames(count_matrix), ]

# convert fields to factors
samples$treatment <- factor(samples$treatment)
samples$time      <- factor(samples$time)
samples$replicate <- factor(samples$replicate)


# make the order of samples match the metadata
count_matrix <- count_matrix[, samples$sample_id]

# build the deseq object (usually called dds) including a simple design
dds <- DESeqDataSetFromMatrix(countData = count_matrix, colData = samples, design = ~ time)

# run deseq2 (this step does the actual normalization)
dds <- DESeq(dds)

# plot dispersion
plotDispEsts(dds)


################################################################################
# summarize results
################################################################################
# our simple model lets us make a very simple results object
res <- results(dds)

head(res)
summary(res)

# order the results by smallest padj, then largest absolute log change
res_ord <- res[order(res$padj, -abs(res$log2FoldChange)),]

# save the file
write.csv(res_ord, file="star_featurecounts_results.csv")

# get a list of the groupings (to use in contrasts if > 2 groups are in your design)
resultsNames(dds)


# perform variance stabilization transformation (move data to a scale less influenced by highly expressed genes)
vsd <- vst(dds)

# plot a PCA using the vst object, color groups by time (0 vs. 3 hours)
plotPCA(vsd, intgroup = c("time"))


# create a contrast with alpha cutoff (first list item is condition from samples object)
res_time <- results(dds, alpha = 0.05, contrast = c("time", "3h", "0h"))

# make a MA plot of differential expression
plotMA(res_time, ylim=c(-12,12))

# now create a contrast in the opposite direction
res_time <- results(dds, alpha = 0.05, contrast = c("time", "0h", "3h"))

# does the MA plot look identical?
plotMA(res_time, ylim=c(-12,12))

# run this, then click on a point on the plot, be sure to hit "Finish" in the upper right of the plot
idx <- identify(res$baseMean, res$log2FoldChange)

# now see the gene name of that point
rownames(res)[idx]

# manually filter the file down to desired padj level...
res_sig <- as.data.frame(res[ which(res$padj < 0.05),])

# ...and sort based on log2fold values ()
res_sig <- res_sig[order(res_sig$padj, -abs(res_sig$log2FoldChange)),]

# write the significant results to file
write.csv(res_sig, file="star_featurecounts_sig_results.csv")

# make a detailed volcano plot
EnhancedVolcano(res, x = 'log2FoldChange',
                lab = row.names(res),
                pCutoff = 1e-100,
                FCcutoff = 2,
                y = 'padj',)

# create a plot for a single gene using the normalized counts
plotCounts(dds, gene="gene-AT4G25480", intgroup="time")

# create a heatmap using the vst object from above (top 20 genes based on log2foldChange)
mat <- assay(vsd)[ head(order(-abs(res$log2FoldChange)), 20), ]
mat <- mat - rowMeans(mat) 
mat <- data.frame(mat)

pheatmap(mat, cluster_rows=TRUE, show_rownames=TRUE,
         cluster_cols=TRUE)

```


## Go futher!

Check out more information for any interesting gene patterns you find on the TAIR database or uniprot.

https://www.arabidopsis.org/locus?name=AT4G25480 (requires login)

https://www.uniprot.org/uniprotkb/Q9M0L0/entry

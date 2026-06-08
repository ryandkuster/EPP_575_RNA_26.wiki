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

/lustre/isaac24/proj/UTK0386/analysis/<your_folder>/05_count/combined.counts.txt

*or*

/lustre/isaac24/proj/UTK0386/completed/05_counts/combined.counts.txt

```
scp <your_netid>@dtn2.isaac.utk.edu:/lustre/isaac24/proj/UTK0386/analysis/<your_folder>/05_count/combined.counts.txt .
```

if you don't have the file, you can grab it from the `completed` directory:
```
scp <your_netid>@dtn2.isaac.utk.edu:/lustre/isaac24/proj/UTK0386/completed/05_count/combined.counts.txt .
```

## RStudio setup

You'll want to first open a new R Script file from the menu `File > New File > R Script`:

<img width="618" height="124" alt="Screenshot 2026-06-08 at 1 25 59 PM" src="https://github.com/user-attachments/assets/2301afe8-b659-4761-8e0e-01ff2bb947d2" />


Go ahead and copy the contents of the RScript below into your new R Script file.

Wherever you end up copying the counts file, you'll need to modify the path to this folder in the R script in the following line to reflect where on your computer the files are located:

```
setwd("/lustre/isaac24/proj/UTK0386/analysis/$USER/05_count")
```

> [!NOTE]
> _Replace "$USER" with your actual netid._

The R script `DESeq_STAR.R` which can be found in EPP_575_RNA/data/R_materials/DESeq_STAR.R or you can just copy the text from the text below and open a new Rscript in RStudio with this information.

### DESeq_STAR.R file contents

```r
# Manually tell RStudio Server where to find the pre-installed R Packages
.libPaths(c("/lustre/isaac24/proj/UTK0386/R"))

# Load up the packages
library(tidyverse)
library(tximport)
library(GenomicFeatures)
library(txdbmaker)
library(pheatmap)
library(DESeq2)
#library(DEGreport)

# create a workding directory
setwd(paste0("/lustre/isaac24/proj/UTK0386/analysis/", Sys.getenv("USER"), "/05_count"))

# give the full path to the "salmon_results" (it should end in "salmon_results"
salmon_dir <- "/Users/ryankuster/Documents/github/EPP_575_RNA_26/data/salmon_output"

# load the gff3 file, then create a transcript database/dataframe for use with deseq
txdb <- makeTxDbFromGFF("/Users/ryankuster/Downloads/EPP_575_RNA_26/IGV/genomic_modified.gff")
keytypes(txdb)
k <- keys(txdb, keytype = "CDSNAME")
str(k)

txdf = AnnotationDbi::select(txdb, k, "GENEID", "CDSNAME")

samples <- read_csv("/Users/ryankuster/Downloads/EPP_575_RNA_26/DESEQ/salmon_output/salmon_data.csv")
Qfiles <- file.path(salmon_dir, samples$quant_file)

# this step imports the count data from salmon
txi <- tximport(files = Qfiles, type = "salmon", txOut = TRUE)
head(txi$counts)
colnames(txi$counts) <- samples$sample_id

# convert fields to factors
samples$treatment = factor(samples$treatment)
samples$time = factor(samples$time)
samples$replicate = factor(samples$replicate)

# now we convert the txi object into a deseq-formatted object
dds <- DESeqDataSetFromTximport(txi = txi, colData = samples, design = ~ treatment + time + treatment:time)
dds <- DESeq(dds, test="LRT", reduced = ~ treatment + time)
dds <- dds[which(mcols(dds)$fullBetaConv),]
res_LRT <- results(dds)

# plot dispersion
plotDispEsts(dds)
vsd <- vst(dds)
plotPCA(vsd, intgroup = c("time"))
plotPCA(vsd, intgroup = c("replicate"))
plotPCA(vsd, intgroup = c("treatment"))

################################################################################
# summarize results
res <- results(dds)
head(res)
summary(res)

# create a contrast with lfcThreshold and alpha cutoff (first list item is condition from samples object)
# here are contrasts we can do:

res_treatment <- results(dds, alpha = 0.05, contrast = c("treatment", "Col", "minusEGTA"))
res_time <- results(dds, alpha = 0.05, contrast = c("time", "3h", "0h"))

plotMA(res_treatment, ylim=c(-12,12))
plotMA(res_time, ylim=c(-12,12))

res_sig <- as.data.frame(res_treatment[ which(res_treatment$padj < 0.05),])
res_sig <- res_sig[order(res_sig$padj, -abs(res_sig$log2FoldChange)),]

write.csv(res_sig, file="salmon_featurecounts_sig_results.csv")
```


## Go futher!

Check out more information for any interesting gene patterns you find on the TAIR database.

https://www.arabidopsis.org/locus?name=AT4G25480

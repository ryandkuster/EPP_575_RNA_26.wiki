# If you'd like to perform RNA-Seq R analyses on your own device, you'll need the following software and packages on your device

**Note**: You can use Open OnDemand RStudio to bypass installation if you'd like.

## Get base R
https://mirrors.nics.utk.edu/cran/

## Install RStudio Desktop (posit) from this link
https://posit.co/downloads/

## From an interactive R session (version 4.6) or RStudio, install the following packages

```
if (!requireNamespace("BiocManager", quietly = TRUE))
  install.packages("BiocManager")

BiocManager::install("AnnotationForge")
BiocManager::install("apeglm")
BiocManager::install("org.At.tair.db", character.only = TRUE)
BiocManager::install("clusterProfiler")
BiocManager::install("DESeq2")
BiocManager::install("EnhancedVolcano")
BiocManager::install("enrichplot")
BiocManager::install("GenomicFeatures")
BiocManager::install("txdbmaker")
BiocManager::install("GO.db")
BiocManager::install("pathview")
BiocManager::install("tximport")
BiocManager::install("gage")
BiocManager::install("WGCNA", force=TRUE)
BiocManager::install("genefilter")

install.packages("ggpubr")
install.packages("pheatmap")
install.packages("RSQLite")
install.packages("tidyverse")
install.packages("magrittr")
install.packages("R.utils")
```



It is recommended to check that these installs work by attempting to load each package using library(), for example:
```
library(AnnotationForge)
library(apeglm)
library("org.At.tair.db", character.only = TRUE)
library(clusterProfiler)
library(DESeq2)
library(EnhancedVolcano)
library(enrichplot)
library(GenomicFeatures)
library(txdbmaker)
library(GO.db)
library(pathview)
library(tximport)
library(gage)
library(WGCNA)
library(genefilter)

library(ggpubr)
library(pheatmap)
library(RSQLite)
library(tidyverse)
library(magrittr)
library(R.utils)
```
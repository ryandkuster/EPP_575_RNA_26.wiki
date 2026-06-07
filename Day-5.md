## Agenda

[Day 5 recording]()

|**Time**|**Lecture**                |**Lab**                             |**Instructor**|
|:-      |:-                         |:-                                  |:-            |
|9:00    |                           | [[Lab 06: DESeq2]]                 | Ryan         |
|9:10    |                           |                                    |              |
|9:20    |                           |                                    |              |
|9:30    |                           |                                    |              |
|9:40    |                           |                                    |              |
|9:50    |                           |                                    |              |
|10:00   |                           |                                    |              |
|10:10   | 10 minute break           | :coffee:                           |              |
|10:20   | [Gene Ontology](https://docs.google.com/presentation/d/124h82WkzUSPc2aVWddZR_8SbTT3CQo1M/edit?usp=share_link&ouid=104985075931094556444&rtpof=true&sd=true)|[Lab 07: GO lab](https://github.com/ryandkuster/EPP_575_RNA_26/blob/main/data/R_materials/gene_ontology.R)|Ryan|
|10:30   |                           |                                    |              |
|10:40   |                           |                                    |              |
|10:50   |                           |                                    |              |
|11:00   |                           |                                    |              |
|11:10   |                           |                                    |              |
|11:20   |                           |                                    |              |

|**Time**|**Lecture**                |**Lab**                             |**Instructor**|
|:-      |:-                         |:-                                  |:-            |
|9:00    |IGV catch-up               |                                    |              |
|9:20    |[Pseudoalignment with Salmon](https://docs.google.com/presentation/d/1YbKzIx3Uq613OEh6cOtk4VkwfN7m7vBMWcutVEweTAM/edit?usp=share_link)|                                    |Ryan          |
|9:30    |                           |[[Lab 05: Read Counting]]           |Ryan          |
|9:40    |                           |                                    |              |
|9:50    |[Count normalization and analysis](https://docs.google.com/presentation/d/1aYvJbZr-z0263aOiSDY2E5xdMcaU1T7OIzPKzahH64k/edit?usp=share_link)|                               |Ryan          |
|10:00   |                           |                                    |              |
|10:10   | 10 minute break           | :coffee:                           |              |
|10:20   |                           |                                    |              |
|10:30   |                           |                                    |              |
|10:40   |                           |Lab 06: set up RStudio and packages | Ryan         |
|10:50   |                           |                                    |              |
|11:00   |                           |[[Lab 06: DESeq2]]              |              |
|11:10   |                           |                                    |              |
|11:20   |                           |                                    |              |

## Day 5 Assignment:

Send the following to rkuster@utk.edu by the end of the day. If you have encountered any issues with accessing materials or command line functionality, please also indicate this in the email.

Previously, we created a results object and MA plot with a contrast (0h vs. 3h) and an adjusted p-value cutoff (FDR) of 0.05:
```
res <- results(dds, alpha = 0.05, contrast = c("hours_cold", "0h", "3h"))
plotMA(res, ylim=c(-10, 10))
```

Send a screenshot or saved image of the original MA plot, then, adjust the alpha value to be much higher or lower and send a screenshot of the new MA plot. What changed between the two plots?

## Writing Assignment

Finally, don't forget that the *Journal Article Writing Assignment* is due one week from today on June 10th. Please feel free to turn this in earlier.

Each student will select a peer-reviewed journal article about RNA-Seq analysis relevant to their field of research and write a two page summary and critical review of the experimental design and analysis methods, due the following Tuesday, June 10th. Email to [rkuster@utk.edu](mailto:rkuster@utk.edu).

The document should cover the following topics (40 points total):
- (10 points) Overview of the study:
  - What is the experimental design?
  - What hypothesis or hypotheses is the experiment trying to address?
  - What were the technical/biological replicates, if present?
  - What software was used?
- (10 points) Critical analysis of the paper:
  - What do you think are two strengths?
  - What do you think are two weaknesses?
  - What other approaches other than RNASeq might address the hypothesis, and if
none, why?
- (10 points) Pick an AI tool (ChatGPT, Claude, Perplexity, NotebookLM, etc.) and ask for
a summary of your publication:
  - Which tool did you use and how did it perform?
  - What aspects of the summary do you think the tool missed?
- (10 points) Reflect on your area of research, or if you don't have one, pick an area you're
interested in:
  - Could the methods used in the publication you chose be applied to your own
work?
    - If yes, how?
    - If no, why not or how might the study be modified to work for you?


## UTK Bioinformatics Resources and HPSC links

OIT HPSC homepage  
https://oit.utk.edu/hpsc

Bioinformatics Computing Support | OIT HPSC  
https://tiny.utk.edu/BCS

Fundamentals of HPC for Bioinformatics workshop series  
https://tiny.utk.edu/HPC-Bioinformatics

Sign up for the UT Bioinformatics Monthly newsletter  
https://tiny.utk.edu/BioinformaticsNewsletter

Getting Help  
Call the OIT Help Desk at [(865) 974-9900](tel:8659749900)

From the OIT HPSC homepage (https://oit.utk.edu/hpsc):  
Submit a service request

Office hours  
OIT HPSC Workshop Recordings: https://oit.utk.edu/hpsc/overview/workshop-recordings/


## Single cell resources

Single-cell best practices – https://www.sc-best-practices.org/preamble.html  
Best practices for single-cell analysis across modalities — A review by the authors of guide above.   https://doi.org/10.1038/s41576-023-00586-w

scverse tutorials – https://scverse.org/learn/

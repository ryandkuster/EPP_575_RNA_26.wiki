## Agenda

[Day 5 recording]()

|**Time**|**Lecture**                |**Lab**                             |**Instructor**|
|:-      |:-                         |:-                                  |:-            |
|9:00    |                           |[[Lab 05: Read Counting]]           |Ryan          |
|9:10    |                           |                                    |              |
|9:20    |[Pseudoalignment with Salmon](https://docs.google.com/presentation/d/1YbKzIx3Uq613OEh6cOtk4VkwfN7m7vBMWcutVEweTAM/edit?usp=share_link)|                                    |Ryan          |
|9:30    |                           |                                    |              |
|9:40    |[Count normalization and analysis](https://docs.google.com/presentation/d/1aYvJbZr-z0263aOiSDY2E5xdMcaU1T7OIzPKzahH64k/edit?usp=share_link)|                               |Ryan          |
|9:50    |                           |                                    |              |
|10:00   |                           |                                    |              |
|10:10   | 10 minute break           | :coffee:                           |              |
|10:20   |                           |[[Lab 06: DESeq2]]              |              |
|10:30   |                           |                                    |              |
|10:40   |                           |                                    |              |
|10:50   |                           |                                    |              |
|11:00   | [Gene Ontology](https://docs.google.com/presentation/d/124h82WkzUSPc2aVWddZR_8SbTT3CQo1M/edit?usp=share_link&ouid=104985075931094556444&rtpof=true&sd=true)|[Lab 07: GO lab](https://github.com/ryandkuster/EPP_575_RNA_26/blob/main/data/R_materials/gene_ontology.R)|Ryan|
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

Send me your top three preferences for the datasets in [[Final Project]] you'd like to work on.


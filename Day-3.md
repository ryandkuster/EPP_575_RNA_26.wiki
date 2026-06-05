## Agenda

[Day 3 recording](https://drive.google.com/file/d/1HWB4QwCplBMojuMuhsLMirsgJJJDLD6K/view?usp=share_link)

|**Time**|**Lecture**                |**Lab**                             |**Instructor**|
|:-      |:-                         |:-                                  |:-            |
|9:00   |[Introduction to RNA-Seq](https://docs.google.com/presentation/d/1tY4RNnrFC92qf-BVxtRKnKnKguSp3QC7Rd6gq5HiWYc/edit?usp=share_link)|                                    |Ryan          |
|9:10    |                           |                                    |              |
|9:20    |[Introduce dataset](https://docs.google.com/presentation/d/14jCNBCDJJ3d6jyXV3c0X8YDpHIQnovUX8Kx3S5NQzrU/edit?usp=share_link)|                                    |Ryan          |
|9:20    |                           |[[Lab 01: Tour of ISAAC NG]]        | Ryan          |
|9:30    |[Library prep and trimming](https://docs.google.com/presentation/d/1joMwoNshzP4FeG3PKBds2gQ8cnaCEMKTGQDsASxx1Do/edit?slide=id.p16#slide=id.p16) |                                    | Ryan           |
|9:40    |                           |                                    |              |
|9:50    |                           |[[Lab 02: QC]]                      | Ryan           |
|10:00   |                           |                                    |              |
|10:10   | 10 minute break           | :coffee:                           |              |
|10:20   |[Mapping With STAR](https://drive.google.com/file/d/1Dji5i2pXS2wxl6xoUWInyYZqVaSTnq8V/view?usp=sharing)      |                                    |Ryan           |
|10:30   |                           |                                    |              |
|10:40   |                           |[[Lab 03: Mapping with STAR]]       | Ryan           |
|10:50   |                           |                                    |              |
|11:00   |                           |[[Lab 04: IGV]]                     |Ryan          |
|11:10   |                           |                                    |              |
|11:20   |                           |                                    |              |

## Day 3 Assignment:

Send the following to rkuster@utk.edu by the end of the day.

- Investigate one set of paired end reads from the raw directory `/lustre/isaac24/proj/UTK0386/data/raw`:
  - How many lines?
  - How many sequences?
  - How long are the sequences?
    - If the sequences vary in length, how can you tell?
  - Bonus challenge (optional): what is the breakdown of sequence lengths?
- How many genes/mRNA features are present in the `/lustre/isaac24/proj/UTK0386/data/reference/genomic.gff`? Explain why these numbers are not identical.


## RNA-Seq benchmarking and best practices

Links to articles and resources for RNA-Seq experimental design:
- [A survey of best practices for RNA-seq data analysis](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-016-0881-8)  
- [RNA-seq differential expression studies: more sequence or more replication?](https://academic.oup.com/bioinformatics/article/30/3/301/228651?login=true)  
- [Optimization of an RNA-Seq Differential Gene Expression Analysis Depending on Biological Replicate Number and Library Size](https://www.frontiersin.org/journals/plant-science/articles/10.3389/fpls.2018.00108/full)  
- [ENCODE best practices](https://www.encodeproject.org/about/experiment-guidelines/)  
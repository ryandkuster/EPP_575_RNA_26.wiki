## Available datasets

Based on Ding et al. 2022, the following comparisons will each provide support for the calcium-dependent model of cold response involving CPK28, NLP7, and downstream COR gene expression. Pick a dataset you find interesting for your own investigative project.

| group A | group B (control) | Student |
|:-|:-|:-|
| WT 24h | WT 0h |   |
| minus_EGTA 3h | minus_EGTA 0h |   |
| minus_EGTA 24h | minus_EGTA 0h | Ryan   |
| nlp7-1 3h | WT 3h | Jasper   |
| nlp7-1 24h | WT 24h | Kalyssa  |
| plus_EGTA 3h | minus_EGTA 3h | Mahadi |
| plus_EGTA 24h | minus_EGTA 24h | Greetja  |

Raw data can be found in `/lustre/isaac24/proj/UTK0386/data/final_project`. You'll need to use the three available reps for each group when performing your analysis.

## Disk space limitations

Because our class is restricted to 1TB in the UTK0386 project, we may run out of project space. Fortunately, every ISAAC-NG user has ~10TB of space in the `scratch` directory. Please consider making your own final project directory in scratch.

```bash
cd $SCRATCHDIR
mkdir -p final_project/data/raw
cd final_project/data/raw
ln -s /lustre/isaac24/proj/UTK0386/data/final_project/*fastq.gz .
cd ..
cp -r /lustre/isaac24/proj/UTK0386/data/reference .
```




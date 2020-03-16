📖 Welcome to the amplicorius wiki!

This repository contains datasets, pipelines and utilities to work with *amplicon metabarcoding*.

* [Datasets](Datasets) - Raw reads. Each dataset has a unique identifier and a description page.
* [Primary Workflows](Primary-Workflows) - Script to process the raw reads to produce a feature table with taxonomy and tree. Each Workflow has a unique identifier and a description page. 
* [Data analysis in R](R-Workflows) - R scripts to process the workflow output. Each R Workflow has a unique identifier 

## File formats
* [Standard R input](R-input) - Standard input files for the R analysis of amplicon data

## Repository structure
```
 / --  datasets/      -- ...        
    |
    +- pipelines/     -- ...           (scripts to produce primary output)
    |
    +- data_analysis/ -- ...           (output of pipelines, divided by dataset)
    |
    +- scripts/       -- rscripts      (scripts to produce "data_analysis" outputs)
                      |
                      +- wrappers      (scripts to produce "pipeline" outputs
                      |
                      +- utilities
                      |
                      +- tests
                    
```
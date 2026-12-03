# Lambert_scRNA_MammaryTumor_PrenatalAlcoholExposure
![GitHub last commit](https://img.shields.io/github/last-commit/MaGIC-Analytics/Lambert_scRNA_MammaryTumor_PrenatalAlcoholExposure)
[![run with docker](https://img.shields.io/badge/run%20with-docker-0db7ed?labelColor=000000&logo=docker)](https://www.docker.com/)
[![run with RStudio](https://img.shields.io/badge/RStudio-75AADB?style=for-the-badge&logo=RStudio&logoColor=white)](https://posit.co/products/open-source/rstudio/)

## Description
This is the code repository for the project with Kristyn Lambert and Wendie Cohick for interrogating the single cell composition of the mammary tumor microenvironment and tumor epithelial subpopulations after prenatal alcohol exposure (PAE). All communications regarding the final publication should be addressed to the corresponding author. Manuscript DOI: 

## Execution
To execute this data, you can use a docker container with the preloaded libraries. Due to the relativistic nature of UMAP, your plots may generate slightly different so double check the reclustering matches the appropriate populations. The final conclusions should be identical (or nearly). 

```bash
docker run --rm -p 8787:8787 -e PASSWORD=${password} -v ~./analysis:/home/rstudio alemenze/abrfseurat
```
This will run an Rstudio instance on your local machine using our prebuilt docker container version that was used for processing this data. You must define a password for the rstudio environment, and change the local directory to the appropriate path of your input data. From there, you can navigate in your browser to [localhost:8787](http://localhost:8787), and access the rstudio environment. 

Then you can follow along with the rmarkdown file provided. 

## Input Data
Input data was raw matrix files (h5) generated from 10X Cell Ranger v7.0.1. Raw fastq files and raw matrices can be found at the Gene Expression Omnibus at accession GSE302576.

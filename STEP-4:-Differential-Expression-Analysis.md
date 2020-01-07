
# Calculation of Differential Gene / Transcript Expression Across Different Experimental Conditions

**All commands are for use in R (unless an example is specified), which can be started by typing the following in the Unix terminal:**

```
R
```
**NOTE** It is convenient to start the R session in the directory that contains the phenotype data file

This step takes the formatted abundance data from StringTie and analyzes it using **Ballgown**. Ballgown is a versatile tool that is used to bridge upstream software and downstream analysis with R.

## Software Used:
1. R
2. Ballgown

### Any additional information and option descriptions can be found in the [Ballgown](https://www.bioconductor.org/packages/devel/bioc/manuals/ballgown/man/ballgown.pdf) and [R](https://www.r-project.org) documentations.

**NOTE:** We will use [Example01](https://github.com/jraslab/RNAseq-pipeline/wiki/STEP-2-&-3:-Transcript-Assembly-and-Abundance-Estimation#output-directory-information) from *STEP 2 & 3 >> Output Directory Information* above throughout as a base for examples.

***

## Input Data:

Ballgown requires Three types of information:
1. Phenotype data
	- This includes phenotypic information about the samples being analyzed. This includes information such as genotype, celltype, etc
2. Expression data
	- This information is the abundance output from StringTie; it includes exon, junction, transcript, and gene expression levels
3. Genomic information
	- This is annotation information such as gene names and coordinate information about exons, introns, transcripts, and genes

Below is a set of commands that will load all the necessary packages that are necessary for 

```
library(ballgown)
library(RSkittleBrewer)
library(genefilter)
library(dplyr)
library(devtools)
```

***

### Creating and Reading in the Phenotype Data file

**NOTE:** You will need a separate phenotype data file for *each* Ballgown object you wish to create.

Before analyzing the sample abundance data in Ballgown, you will have to create a phenotype data file to describe the samples, formatted and saved as a `.csv` (comma-separated values) file. It is convenient to save the .csv file in the `dataDir` directory.

This file is meant to contain information about the RNA-seq samples that will be used to differentiate and compare samples from one another in statistical analysis on the ballgown object.

#### Format:

- Each row should describe **one** sample
- Each column should describe **one** variable
- the sample ids should match the names of the sample files in the directories created by StringTie

Below is an example of a phenotype data file using Example01:

```
"ids", "celltype", "genotype"
"epimu01", "epidermis", "mutant"
"epimu02", "epidermis", "mutant"
"epiwt01", "epidermis", "wildtype"
"epiwt02", "epidermis", "wildtype"
```
Run the following command to read the file into Ballgown:
```
pheno_data = read.csv("pheno_data.csv")
```
- The parameter can be a path to the file 

**NOTE:** It is important that the sample ids in your phenotype data file...
	1. match the sample directory names
	2. are in the **same order** as the sample directories are in the `dataDir` directory.

You can check file names match with the following command, where pheno_data is the variable you read your phenotype data into and dataDir is the `dataDir` directory mentioned earlier

```
all(pheno_data$ids == list.files("dataDir"))
```

***

### Creating the Ballgown Object

The Ballgown package takes three parameters to read in expression data with the `ballgown` command.

1. `dataDir`
	- The parent directory where the data is stored
	- In this case, `dataDir = ballgownObject01`
	- `dataDir` can be specified as a full path to the directory, in case the R session was started in a directory not containing `dataDir`
2. `samplePattern`
	- A pattern that is present in the sample names used to specify which subfolders are to be included in the ballgown object
	- In this case, `samplePattern = epi`
3. `pData` 
	- The variable containing the phenotypic information previously loaded into Ballgown
	- In this case, `pData = pheno_data`

To create the actual Ballgown object, run the following command:

```
bg_object = ballgown(dataDir = "ballgownObject02", samplePattern = "epi", pData = pheno_data)
```

The following command will filter out genes that have zero expression across all samples:

```
bg_object_filt = exprfilter(bg_object, cutoff=0)
```

***

### Identify *Genes* that are Significantly Differentially Expressed

Run the following command to find genes that are differentially expressed between certain variables.

```
dif_genes = stattest(bg_object_filt, feature = "gene", covariate = "genotype", getFC = TRUE, meas = "FPKM")
```
Here, `covariate` is the variable that is different between the samples. Genes would be differentially expressed due to this variable

**NOTE:** 
- We can correct for variation in expression due to other variables we want to control with the `adjustvars` option
- We can look for differentially expressed *transcripts* by changing `feature = "gene"` to `feature = "transcripts"`
- Load the gene names and gene IDs into the transcript data frame with the following command

```
dif_transcripts = data.frame(geneNames = ballgown::geneNames(bg_object_filt), geneIDs = ballgown::geneIDs(bg_object_filt), dif_transcripts
```
The `arrange` function can be used to sort the data frames. For example, by *increasing* p-values:

```
dif_genes = arrange(dif_genes, pval)
```
To go from *decreasing* p-values:

```
dif_transcripts = arrange(dif_transcripts, desc(pval))
```

### Write the Data to an External Output File

***The file will be written to the directory that the R session was started in***

```
write.csv(dif_genes, "dif_genes.csv")
write.csv(dif_transcripts, "dif_transcripts.csv")
```

Setting the `row.names` option to `FALSE` will omit the header names from the output file
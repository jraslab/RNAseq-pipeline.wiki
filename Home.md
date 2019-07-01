# Introduction

This repository follows the protocol outlined in [Nature Journal](https://www.nature.com/articles/nprot.2016.095) with additional preprocessing and analysis steps. The ultimate goal of this pipeline is to process raw RNAseq data and compute differential expression analysis between experimental conditions.

Within this repository, you will find software and methods for completing the above task.

## Overview of Steps

### Pre-alignment Steps

* Demultiplex Sequencing data to group by sample
* Perform quality control check on raw RNA read data

### Main RNAseq Pipeline Steps

1. Alignment of reads to a known reference genome
2. Assembly of alignments into full-length transcripts
3. Quantification of gene and transcript expression levels. Export in a Ballgown readable format
4. Calculation of differential gene and transcript expression across different experimental conditions

### Software Necessary

* [Demultiplexer](https://github.com/NuttyLogic/Demultiplexer)
	- __requires python > 3.4__
	- Download from GitHub repository, extract, and run
* [FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/)
	- Quality Control 
* [MultiQC](https://multiqc.info)
	- Quality Control sample summary report
* [HISAT2](https://ccb.jhu.edu/software/hisat2/index.shtml)
	- Accomplishes step 1
* [SAMtools](http://www.htslib.org/)
* [StringTie](https://ccb.jhu.edu/software/stringtie/index.shtml?t=manual)
	- Accomplishes steps 2 and 3
* [gffcompare](http://ccb.jhu.edu/software/stringtie/gff.shtml#gffcompare)
* [R](https://www.r-project.org)
	- Data visualization. Required to use Ballgown
	* Packages Necessary:
		- devtools
		- [Ballgown](https://github.com/alyssafrazee/ballgown)
			- Accomplishes step 4
			- Link to [documentation](https://www.bioconductor.org/packages/devel/bioc/manuals/ballgown/man/ballgown.pdf)
		- [RSkittleBrewer](https://github.com/alyssafrazee/RSkittleBrewer)
		- genefilter
		- dplyr
		- ggpubr
		- corrplot
		- PerformanceAnalytics

		
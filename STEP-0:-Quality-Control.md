# Pre-Alignment Quality Control

**This step should be completed prior to alignment steps**

The primary goal of quality control is to ensure the samples moving forward for downstream analysis are of substantial quality. 

## Software Used:
1. FastQC
2. MultiQC

### Any additional information and option descriptions can be found on the [FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/) and [MultiQC](https://multiqc.info) websites.

## FastQC Setup

**_Note: FastQC requires a Java Runtime Environment (JRE) to run. On OSX, a Java Development Kit (JDK) is also required._**

This pipeline runs FastQC in the **non-interactive** mode. Running just `fastqc` will try to open the graphical user interface.

To run FastQC on multiple files, simply list the names of the files and indicate the output directory

```
fastqc -o /path/to/output/directory file1.fastq file2.fastq file3.fastq ...
```
**Options that are particularly useful**

* `-o/--outdir </path/to/output/directory>` : Specifies the directory to write HTML output files to
* `-f/--format` : Specifies the file type. Valid formats are bam, sam, bam_mapped, sam_mapped and fastq. There is normally file format detection, but you can specify to be safe.

Running `fastqc --help` will give a full list of available options

There is also a video tutorial available [here](https://www.youtube.com/watch?v=bz93ReOv87Y).

**Detailed descriptions of analysis modules results can be found [here](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/).**

## MultiQC

To run MultiQC, simply navigate to the desired analysis directory and run:

```
multiqc .
```
You can also specify a specific directory or directories:
```
multiqc /path/to/directory1/ /path/to/directory2/
```

**Option that is particularly useful**

* `-x/--ignore <string>` : Specifies the string used to match to files, paths, and directories to ignore. This can be specified multiple times.

## Correlation Test Between Sample Replicates

Refer to [this section](https://github.com/jraslab/RNAseq-pipeline/wiki/STEP-5:-Visualization-of-Data#visualizing-correlation-matrix-between-sample-replicates) for a tutorial on how to check the variation between sample replicates.
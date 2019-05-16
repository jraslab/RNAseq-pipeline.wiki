# Alignment to a Known Reference Genome

## Software Used:
1. Hisat2
2. Samtools

## Building an Index for alignment

Some organisms have prebuilt indexes available on the HISAT2 website, while others require you to build an index yourself. If a prebuilt index is available, it is generally encouraged to utilize the index rather than building your own, as you will result in an identical index. 

Additionally, building an index can require significantly more memory than the actual alignment step. If you wish to use the `--ss` or `--exon` option to build an index that considers known splice-site and exon information from the genome annotation file (`.gtf` format), it can require about 160 GB of RAM for the whole human genome.

Excluding these options, you can build an index for alignment on a regular 8GB desktop computer with the following command. More information can be found in the [HISAT2 manual](http://ccb.jhu.edu/software/hisat2/manual.shtml).

```
hisat2-build [options] reference/genome/file.fa ht2_base
```

Here, ht2_base is the base name for the .ht2 output files. For example, if ht2_base = chr19, the index files would be named chr19.1.ht2, chr19.2.ht2, ...

Reference genome files can be obtained in many ways. A popular option is to download the reference genome for your organism of choice from the [Ensembl](https://www.ensembl.org/info/about/mirrors.html) website (Choose your preferred mirror site at this link).
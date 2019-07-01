# Demultiplexing to Sort by Sample

This step may be optional depending on the starting point of your data. If your data is currently **NOT** organized by sample condition, this step is necessary. This package also converts `.qseq` files to `.fastq` files; this can be useful for downstream analysis.

## Software Used:
1. Demultiplexer

**Requires Python 3.4 or greater**

### Any additional information and option descriptions can be found on the [Demultiplexer](https://github.com/NuttyLogic/Demultiplexer) GitHub. There are also numerous examples to reference.

## General Usage:

```
python3 Demultiplex.py -D /path/to/data/directory/ -S /path/to/sample_key_file.txt -L file_type_labels -I list_of_input_files -O /path/to/output/directory/
```

**Option Descriptions**

* `-D </path/to/data/directory/` : Specifies the directory where the input files are stored
* `-S </path/to/saple_key_file.txt>` : File holds information about the barcode for each sample
* `-L input_file_labels` : String of `r` and `b` characters labeling input files as either read or barcode files. Should be in the same order as input files. Example: br
* `-I list_of_input_files` : List of qseq files with the prefix and suffix separated by a `^` character. Example: s_1_1_^.qseq.txt s_1_2_^.qseq.txt. The ^ replaces the file number, considering all files with the specified prefixes and suffixes. This is similar to the use of `*` in bash.
* `-O </path/to/output/directory/>` : Specifies the directory to write the output to

### Sample Key Formatting:

#### Single Index:
```
barcode \tab sample_name
```

#### Dual Index:
```
barcode \tab barcode \tab sample_name
```
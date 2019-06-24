# Software Installation and Setup

__NOTE:__ All instructions are under the assumption that work is being done on a Linux (Ubuntu) machine and commands will either be run from a __Unix shell prompt__ from a terminal window or from the R environment. 

To be able to access exec commands from any location in the terminal without having to specify paths, create two directories in which one stores downloaded and installed software directories and the other contains copies of the executables added to your `$PATH` variable

### Make Storage Directory
```
mkdir -p ~/rnaseq/
```
### Make Executables Directory
```
mkdir -p ~/bin/
```
### Add Executables Directory to $PATH
Add the following commands to your ~/.profile file to make these changes permanent.
__Note: Some systems have already added this directory to PATH once the directory is made__

Navigate to `~/.profile` and edit with `vim` to edit `$PATH` variable
```
cd ~/
vim .profile
```
Once in `vim`, hit "i" on your keyboard to enter "__INSERT__" mode and add the following to your `~/.profile` file

```
PATH="$HOME/bin:$PATH"
```
Hit the "esc" key to quit "__INSERT__" mode. Type `:wq` to write to `~/.profile` and quit `vim`

## Download and Install Software
The following instructions will install the software listed above and copy the necessary executables to the Executables folder

__Note:__ commands below may not install the latest software. The links provided above can be used to verify and download the latest versions

### Demultiplexer
Download from GitHub linked above

### FastQC

**_Note: FastQC requires a Java Runtime Environment (JRE) to run. On OSX, a Java Development Kit (JDK) is also required._**

```
cd ~/rnaseq/

wget https://www.bioinformatics.babraham.ac.uk/projects/fastqc/fastqc_v0.11.8.zip --no-check-certificate
unzip fastqc_v0.11.8.zip

cd FastQC/
chmod 755 fastqc
```
To run FastQC from anywhere, make a link to the original wrapper script:
```
sudo ln -s /path/to/FastQC/fastqc $HOME/bin/fastqc
```
The path to the wrapper script should be `/rnaseq/FastQC/fastqc` , if placed in the directory as shown above.

### MultiQC

It is easiest to install MultiQC with pip:

```
pip install multiqc
```

To update:
```
pip --update multiqc
```
### SAMtools
Download, unpack, and configure 
```
cd ~/rnaseq/

wget https://github.com/samtools/samtools/releases/download/1.9/samtools-1.9.tar.bz2
bunzip2 samtools-1.9.tar.bz2
tar -xvf samtools-1.9.tar

cd samtools-1.9
make
./samtools

cp samtools-1.9/samtools $HOME/bin
```
### HISAT2
```
cd ~/rnaseq/

wget ftp://ftp.ccb.jhu.edu/pub/infphilo/hisat2/downloads/hisat2-2.1.0-Linux_x86_64.zip
unzip hisat2-2.1.0-Linux_x86_64.zip
cd hisat2-2.1.0

cp hisat2-2.1-0/hisat2* hisat2-2.1.0/*.py $HOME/bin
```

### StringTie
```
cd ~/rnaseq/

wget http://ccb.jhu.edu/software/stringtie/dl/stringtie-1.3.4d.Linux_x86_64.tar.gz
tar -xzvf stringtie-1.3.4d.Linux_x86_64.tar.gz

cp stringtie-1.3.4d.Linux_x86_64/stringtie $HOME/bin
```
### gffcompare
```
cd ~/rnaseq/

wget http://ccb.jhu.edu/software/stringtie/dl/gffcompare-0.10.6.Linux_x86_64.tar.gz
tar -xzvf gffcompare-0.10.6.Linux_x86_64.tar.gz

cp gffcompare-0.10.6.Linux_x86_64.tar.gz/gffcompare $HOME/bin
cp gffcompare-0.10.6.Linux_x86_64.tar.gz/trmap $HOME/bin
```
### R
Install the R package by adding the CRAN repository
```
sudo apt install apt-transport-https software-properties-common

sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys E298A3A825C0D65DFD57CBB651716619E084DAB9
sudo add-apt-repository 'deb https://cloud.r-project.org/bin/linux/ubuntu bionic-cran35/'

sudo apt update
sudo apt install r-base

sudo apt install build-essential
```
To verify that installation was successful, run `R --version`

#### devtools
Install dependencies for devtools and start an R session as a root user
```
sudo apt install build-essential libcurl4-gnutls-dev libxml2-dev libssl-dev

sudo -i R
```
Install devtools in R Session
```
install.packages('devtools')
```
#### Ballgown
```
source("http://bioconductor.org/biocLite.R")
biocLite("ballgown")
```
#### RSkittleBrewer
```
devtools::install_github('alyssafrazee/RSkittleBrewer')
```
#### genefilter, dplyr
```
biocLite(c("genefilter", "dplyr"))
```
#### ggpubr
From GitHub:
```
devtools::install_github("kassambara/ggpubr")
```
Or, from CRAN:
```
install.packages("ggpubr")
```

#### corrplot
```
install.packages("corrplot")
```

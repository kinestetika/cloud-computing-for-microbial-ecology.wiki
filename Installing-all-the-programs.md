Installation of all the programs we need for microbial ecology is a lot of work and sometimes requires considerable expertise. The installations are a work in progress as new, better versions of programs appear at unpredictable times and installations need to be updated regularly. Sometimes, newer programs are developed that can replace older ones.

My hope is that we will be able to share the installed programs as a community resource, available to all in a public cloud storage bucket. This will make everybody's life easier and will improve reproducibility. What I'm sharing here, is my experience installing the programs listed at [[Scope-and-List-of-Programs]]. Hopefully, you will be able to use the outcome of this process and will not need to do this yourself.

## Scripts for automated installation

Note that this repository provides bash scripts ("create-bio-bin-..." that enable automated installation of programs, perl, python and R modules and generation of a profile file to add all programs to your path.  

## Cookbook

1. **Considerations and design choices of the installation.** Programs come in different kinds - (a) compiled programs (b) python programs (c) R programs (d) perl programs (e) java programs. For flexibility, it is best to keep all the programs and their libraries separate from the operating system - but outside user directories. We'll install everything on a separate disk, which we'll mount at `/bio/bin`. This means we'll need to make use of $PATH, to make sure the operating system is able to find our programs. To keep the diskspace limited (we need to pay for the space we use, long-term), I'm avoiding [bioconda](https://bioconda.github.io/user/install.html#install-conda), but for programs with outdated dependencies, it can be necessary. Generally, programs provide instructions on how to install them on their website. Also, these websites will indicate what other programs they need installed to run - "dependencies". The [[Scope-and-List-of-Programs]] includes all dependencies - libraries needed are listed here, or already installed as packages on the arch linux compute instance. After installing everything, my `/bio/bin` folder looks like this (list created with `du -d 1 -c -h /bio/bin`):
***
`297M	./util`  
`42M	./align`  
`39M	./perl`  
`1.3G	./nanopore`  
`535M	./analysis`  
`314M	./r`  
`5.5G	./repeats`  
`274M	./binning`  
`939M	./annotate`  
`390M	./map`  
`437M	./assembly`  
`776M	./search`  
`2.7G	./python_env`  
`243M	./fastq`  
`90M	./trees`  
`12G	./miniconda`  
`246M	./ribosomal`  
`26G	.`  
`26G	total`
***

It is interesting to see that the one program we installed using bioconda, antismash, almost takes up as much space as all the other programs combined. 

Note that we have already installed many helper programs of the software-to-be-installed in the form of arch linux/pacman packages (see [[Getting started with Google Cloud]]), when we entered (no need to repeat this here):

`gcloud>sudo pacman -S base-devel nano python tk curl r jre-openjdk ruby cuda cairo pango python-pip python-virtualenv zip unzip gsl jdk-openjdk python-h5py graphviz xerces-c pigz git apache cpanminus glpk gnuplot` 

2. **Create the disk and mount it**. The current installation takes up ~30Gb (see above). On google cloud, we can start by using the SDK to create a 40Gb disk and attach it our arch-linux compute instance:

`>gcloud compute disks create bio-bin --size 40 --type pd-standard`  
`>gcloud compute instances attach-disk arch-image --disk bio-bin`

After logging into the cloud server with ssh, we can check out if we can see the disk:

`gcloud>lsblk`

If all went well, the disk has appeared as `/dev/sdb`. It first needs to be partitioned and formatted:

`gcloud>sudo cfdisk /dev/sdb` (create new `gpt` partition table, add partition, write table to disk, exit)   
`gcloud>sudo mkfs.ext4 -m 0 -E lazy_itable_init=0,lazy_journal_init=0,discard /dev/sdb1`  

The [google tutorial](https://cloud.google.com/compute/docs/disks/add-persistent-disk#formatting) omits creating a partition table, this leads to problems if you ever need to increase the size of the disk - YOU DO NEED TO CREATE A PARTITION TABLE FIRST. 

Then, we can create our folder `/bio/bin`, use it to mount the new disk, and give ourself permission to use write it:

`gcloud>sudo mkdir /bio`  
`gcloud>sudo mkdir /bio/bin`  
`gcloud>sudo mount -o discard,defaults /dev/sdb1 /bio/bin`  
`gcloud>sudo chmod -R a+wX /bio/bin`

Later we can add the disk to `/etc/fstab/` so that it will be automatically mounted each time we fire up our compute (see [[Installing all the databases]] for help on that).

Now we're ready to install the programs.

3. **Compiled programs - precompiled binaries.** The installation of these programs simply consists of downloading the program and putting the file or folder in the right place. From our list, the following programs fall into this category:

>[bowtie2](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml), [clustalo](http://www.clustal.org/omega/), [diamond](https://github.com/bbuchfink/diamond), [fasttree](https://microbesonline.org/fasttree/#Install), [fraggenescan](https://sourceforge.net/projects/fraggenescan/files/latest/download), [gblocks](http://molevol.cmima.csic.es/castresana/Gblocks.html), [glimmerHMM](https://ccb.jhu.edu/software/glimmerhmm/man.shtml), [guppy](https://community.nanoporetech.com), [megahit](https://github.com/voutcn/megahit), [mash](https://github.com/marbl/Mash), [metabat](https://bitbucket.org/berkeleylab/metabat/downloads/), [mothur](https://github.com/mothur/mothur/releases/tag/v1.45.2), [muscle](https://www.drive5.com/muscle/downloads.htm), [ncbi blast](https://blast.ncbi.nlm.nih.gov/Blast.cgi?CMD=Web&PAGE_TYPE=BlastDocs&DOC_TYPE=Download), [pplacer](https://github.com/matsen/pplacer), [spades](https://github.com/ablab/spades#sec2.1), [sratoolkit](https://trace.ncbi.nlm.nih.gov/Traces/sra/sra.cgi?view=software), [tandem repeat finder](http://tandem.bu.edu/trf/trf.html), [uchime](https://drive5.com/uchime/uchime_download.html), [usearch](https://drive5.com/usearch/download.html), [vsearch](https://github.com/torognes/vsearch)

A typical procedure consists of going to website of the program, copying the download link for the binary matching our operating system (linux/unix 64 bits i86), and typing:

`cloud>wget PASTE_DOWNLOAD_LINK`  
`cloud>tar -zxf DOWNLOADED_FILE`

Then, you need to inspect the folder and copy the executable files to the /bio/bin folder, or - to keep things organized - subfolders of /bio/bin.

**Notes:**
* **Guppy** can be downloaded from the nanopore community website - after that, transfer it to your cloud server using `scp`.
* **Mother** You need to choose the "noreadline" version.  
* **FastTee** You need the multithreaded version with SSE and OpenMP 

4. **Compiled programs - programs still needing compilation.** These programs require compilation after download, before they can be run. These programs are often coded in C or C++. From our list, the following programs fall into this category:

>[aragorn](https://www.ansikte.se/ARAGORN/Downloads/), [bcftools](https://www.htslib.org/download/), [bedtools2](https://github.com/arq5x/bedtools2), [bowtie](https://sourceforge.net/projects/bowtie-bio/files/bowtie/1.3.0/), [cdhit](https://github.com/weizhongli/cdhit), [crass](https://github.com/ctSkennerton/crass), [genometools](http://genometools.org/pub/), [hmmer](http://hmmer.org/download.html), [idba](https://github.com/loneknightpy/idba), [mafft](https://mafft.cbrc.jp/alignment/software/), [maxbin2](https://sourceforge.net/projects/maxbin2/), [mcl](https://www.micans.org/mcl/), [minced](https://github.com/ctSkennerton/minced), [mummer](https://github.com/mummer4/mummer), [prodigal](https://github.com/hyattpd/Prodigal), [pullseq](https://github.com/bcthomas/pullseq), [raxml](https://github.com/stamatak/standard-RAxML), [recon](http://www.repeatmasker.org/RepeatModeler/), [repeatscout](https://github.com/mmcco/RepeatScout), [samtools](https://www.htslib.org/download/)

If the program is on a project page, we need to use `wget` and `tar` to obtain and unpack the code, as above. If the program has a github page, the first step consists of:

`cloud>git clone GITHUB_LINK`

Next, we read the README or INSTALL file. We follow the instructions. Sometimes we're instructed to configure the build environment first:

`cloud>./configure`

Usually, compilation is next:

`cloud>make`

Finally, the executable programs are transferred to their final destination. For this, we will want to point the install script to our custom folder, `/bio/bin`, usually by using the PREFIX parameter:

`cloud>make install --PREFIX=/bio/bin`

Notes:
* **Mummer**: I had to follow a link in the issues to find a tarball with a configure script, creates .so files, requires setting LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$BIOINF_PREFIX/analysis/mummer/lib
* **mcl**: Code is no longer compatible with current compilers. I'm using a version I compiled many years ago.

5. **Python programs.** Python programs are scripts that do not need compilation during install. Python programs are generally a joy to install. From our list, the following programs include python scripts:

>[checkm](https://github.com/Ecogenomics/CheckM/wiki/Installation#how-to-install-checkm), [concoct](https://github.com/BinPro/CONCOCT), [cutadapt](https://cutadapt.readthedocs.io/en/stable/), [drep](https://drep.readthedocs.io/en/latest/installation.html), [EukRep](https://github.com/patrickwest/EukRep), [flye](https://github.com/fenderglass/Flye/), [gtdbtk](https://ecogenomics.github.io/GTDBTk/installing/index.html), [instrain](https://github.com/MrOlm/instrain), [iRep](https://github.com/christophertbrown/iRep), [MinPath](https://github.com/mgtools/MinPath), [prothint](https://github.com/gatech-genemark/ProtHint), [vamb](https://github.com/RasmussenLab/vamb), [virsorter2](https://github.com/jiarong/VirSorter2) 

First we create a virtual environment for the python programs, and activate it:

`cloud>cd /bio/bin`  
`cloud>python -m virtualenv python_env`  
`cloud>source python_env/bin/activate`

Now, we can install the programs using `pip`. Many python programs depend on certain public python libraries. In some cases, these are installed automatically. In others, you need to manually them yourself, first. For example, for checkm:

`(python_env) cloud>pip3 install numpy`  
`(python_env) cloud>pip3 install matplotlib`  
`(python_env) cloud>pip3 install pysam`  
`(python_env) cloud>pip3 install checkm-genome`

Note that for simplicity, I have all python programs in the same virtual environment.

**Notes:**
* **Concoct**: To install its dependencies you need to first clone the git archive, cd into the folder and run `pip install -r requirements.txt`. Then: `'python setup.py install`.
* **MinPath**: You need to delete the first line of `MinPath.py` with `nano`. Then, you need to make the file excutable (`chmod a+x MinPath.py`) and copy everything in the installation folder into `/bio/bin/python_env/bin`.


6. **R programs**. R programs are scripts that do not need compilation during install. Like Python scripts, they are generally easy to install. From our list, the following programs depend on R scripts:

>[fastani](https://github.com/ParBLiSS/FastANI), [dastool](https://github.com/cmks/DAS_Tool), [dada2](https://benjjneb.github.io/dada2/index.html), [metaamp](https://github.com/xiaoli-dong/metaamp)

Together, these programs need the following libraries:

>genoPlotR, data.table, doMC, ggplot2, optparse, seqinr, tibble, bioconductor

First we create a folder for the R libraries, set the environment variable to tell R where its libraries are, and start R:

`cloud>cd /bio/bin`  
`cloud>mkdir r`  
`cloud>export R_LIBS=/bio/bin/r`  
`cloud>R`

Then, we install the libraries (note that the libraries will get compiled during installation):

`r>install.packages(c("genoPlotR", "data.table", "doMC", "ggplot2", "optparse", "seqinr", "tibble", "bioconductor"))`
 
Finally, we install dada2 and quit R:

`r>BiocManager::install("dada2", lib ="/bio/bin/r")`  
`r>quit()`

To install the dastool R libraries (note that download link may change if a newer version gets published):

`cloud>wget https://github.com/cmks/DAS_Tool/archive/refs/tags/1.1.2.tar.gz`  
`cloud>tar -zxf 1.1.2.tar.gz`  
`cloud>cd DAS_Tool-1.1.2/`  
`cloud>R CMD INSTALL ./package/DASTool_1.1.2.tar.gz`

7. **Perl programs.** Perl programs are scripts that do not need compilation during install. From our list, the following programs include perl scripts:

>[ANIcalculator](https://ani.jgi.doe.gov/html/anicalculator.php), [metaamp](https://github.com/xiaoli-dong/metaamp), [metaerg](https://github.com/xiaoli-dong/metaerg), [phyloflash](https://github.com/HRGV/phyloFlash/releases), [prokka](https://github.com/tseemann/prokka), [prothint](https://github.com/gatech-genemark/ProtHint), [repeatmasker](http://www.repeatmasker.org/RepeatMasker/), [repeatmodeller](http://www.repeatmasker.org/RepeatModeler/)

Together, these programs need the following libraries:

>Time::Piece XML::Simple Digest::MD5 Bio::Perl Archive::Extract Bio::DB::EUtilities DBD::SQLite DBI File::Copy::Recursive HTML::Entities LWP::Protocol::https SWISS::Entry SWISS::KW LWP::Simple FindBin JSON Number::Format Statistics::Descriptive File::Slurp MCE::Mutex threads YAML Thread::Queue Math::Utils SWISS::Entry SWISS::KW
 
The Perl libraries needed by these programs can be tricky to install in a custom location. The steps I took consisted of:

`cloud>cpan`

This initializes the perl library manager. Accept all default options. When done, you need to log in and out. After this, you can install the libraries to a custom location using [cpanm](https://metacpan.org/pod/distribution/App-cpanminus/bin/cpanm):

`cloud>cpanm --force --local-lib-contained /bio/bin/perl Time::Piece XML::Simple Digest::MD5 Bio::Perl Archive::Extract Bio::DB::EUtilities DBD::SQLite DBI File::Copy::Recursive HTML::Entities LWP::Protocol::https SWISS::Entry SWISS::KW LWP::Simple FindBin JSON Number::Format Statistics::Descriptive File::Slurp MCE::Mutex threads YAML Thread::Queue Math::Utils`

Unfortunately, the two [Swissknife](http://swissknife.sourceforge.net/) modules are not in cpan. To install them:

`cloud>wget https://sourceforge.net/projects/swissknife/files/latest/download`  
`cloud>tar -zxf download`  
`cloud>cd swissknife_1.80`  
`cloud>perl Makefile.PL`  
`cloud>cp -r lib/SWISS /bio/bin/perl/lib/perl5`

To let Perl know where it can find its libraries, we can use an environment variable:

`cloud>export PERL5LIB=/bio/bin/perl`

**Notes**
* **RepeatModeller** includes RMBlast, a patch to NCBI blast that needs to be compiled from source.

8. **Java programs.** From our list, the following contain java code:

> [bbmap](https://sourceforge.net/projects/bbmap/), [fastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/), [minced](https://github.com/ctSkennerton/minced)

The installation of these programs consists of downloading (with `wqet` or `git`), unpacking (with `tat`) and adding the directories to $PATH.

9. **Programs installed with Bioconda.** From our list, the following needs to be installed this way:

> [antiSMASH](https://docs.antismash.secondarymetabolites.org/install/)

Proceed as follows (instructions [here](https://bioconda.github.io/user/install.html#install-conda)):

`cloud>curl -O https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh`
`cloud>sh Miniconda3-latest-Linux-x86_64.sh` (set the installation dir to /bio/bin/miniconda)  
`cloud>conda config --add channels default`  
`cloud>conda config --add channels bioconda`  
`cloud>conda config --add channels conda-forge`  
`cloud>conda config --set auto_activate_base false`  
`cloud>conda create -n antismash antismash`  

9. **Setting the environment variables, including $PATH**. We need to make sure the system is able to find all our programs and libraries by setting some environment variables. For my installation, I created a file, `/bio/bin/profile` which sets the PATH and all other variables. After logging in and mounting the disk with all the programs at `/bio/bin`, I can now make the programs available by running:

`cloud>source /bio/bin/profile`

When you want to use the python programs - which remain hidden in their virtual environment for now, you need to activate the environment with:

`cloud>source /bio/bin/python_env/bin/activate`

This command will also add `/bio/bin/python_env/bin` to the PATH. When you're done:

`(python_env) cloud>deactivate`

Note that some non-python programs, such as `metaerg` depend on python programs (`minpath` in this case), so you do need to activate the python environment, even though `metaerg` is not a python program itself.

The profile file looks as follows:

***
`export BIOINF_PREFIX=/bio/bin`  
`PATH=$PATH:$BIOINF_PREFIX/align`  
`PATH=$PATH:$BIOINF_PREFIX/anaconda`  
`PATH=$PATH:$BIOINF_PREFIX/analysis`  
`PATH=$PATH:$BIOINF_PREFIX/analysis/mummer/bin`  
`PATH=$PATH:$BIOINF_PREFIX/annotate/prothint/bin`  
`PATH=$PATH:$BIOINF_PREFIX/assembly`  
`PATH=$PATH:$BIOINF_PREFIX/assembly/megahit`  
`PATH=$PATH:$BIOINF_PREFIX/assembly/spades`  
`PATH=$PATH:$BIOINF_PREFIX/assembly/idba`  
`PATH=$PATH:$BIOINF_PREFIX/binning`  
`PATH=$PATH:$BIOINF_PREFIX/binning/metabat`  
`PATH=$PATH:$BIOINF_PREFIX/binning/DAS_Tool`  
`PATH=$PATH:$BIOINF_PREFIX/fastq`  
`PATH=$PATH:$BIOINF_PREFIX/fastq/FastQC`  
`PATH=$PATH:$BIOINF_PREFIX/fastq/sratoolkit`  
`PATH=$PATH:$BIOINF_PREFIX/map`  
`PATH=$PATH:$BIOINF_PREFIX/map/bbmap`  
`PATH=$PATH:$BIOINF_PREFIX/map/bowtie2`  
`PATH=$PATH:$BIOINF_PREFIX/map/bowtie`  
`PATH=$PATH:$BIOINF_PREFIX/map/samtools/bin`  
`PATH=$PATH:$BIOINF_PREFIX/map/bcftools/bin`  
`PATH=$PATH:$BIOINF_PREFIX/map/miniconda/bin`  
`PATH=$PATH:$BIOINF_PREFIX/nanopore/guppy-cpu`  
`PATH=$PATH:$BIOINF_PREFIX/nanopore/guppy-cuda`  
`PATH=$PATH:$BIOINF_PREFIX/annotate`  
`PATH=$PATH:$BIOINF_PREFIX/repeats`  
`PATH=$PATH:$BIOINF_PREFIX/repeats/RepeatMasker`  
`PATH=$PATH:$BIOINF_PREFIX/repeats/RepeatModeler`  
`PATH=$PATH:$BIOINF_PREFIX/repeats/recon`  
`PATH=$PATH:$BIOINF_PREFIX/ribosomal`  
`PATH=$PATH:$BIOINF_PREFIX/ribosomal/phyloflash`  
`PATH=$PATH:$BIOINF_PREFIX/search`  
`PATH=$PATH:$BIOINF_PREFIX/search/blast`  
`PATH=$PATH:$BIOINF_PREFIX/search/hmmer`  
`PATH=$PATH:$BIOINF_PREFIX/trees`  
`PATH=$PATH:$BIOINF_PREFIX/util`  
`PATH=$PATH:$BIOINF_PREFIX/util/cd-hit`  
`PATH=$PATH:$BIOINF_PREFIX/util/bedtools2/bin`  
`PATH=$PATH:$BIOINF_PREFIX/ribosomal/mothur`  
`PATH=$PATH:$BIOINF_PREFIX/ribosomal/metaamp/bin`  
`PATH=$PATH:$BIOINF_PREFIX/annotate/prokka/bin`  
`PATH=$PATH:$BIOINF_PREFIX/annotate/metaerg/bin`  
`PATH=$PATH:$BIOINF_PREFIX/perl/bin`   
`export PATH`   
`export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$BIOINF_PREFIX/analysis/mummer/lib`  
`export MAFFT_BINARIES=$BIOINF_PREFIX/align/mafft-7.475-with-extensions/binaries`  
`export GTDBTK_DATA_PATH=/bio/databases/gtdb/release202/`  
`export PHYLOFLASH_DBHOME=/bio/databases/phyloflash138.1`  
`export PERL5LIB=/bio/bin/perl:/bio/bin/perl/lib/perl5:$PERL5LIB`  
`export R_LIBS=/bio/bin/r:$R_LIBS`
***

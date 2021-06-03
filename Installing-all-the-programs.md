Installation of all the programs we need for microbial ecology is a lot of work and sometimes requires considerable expertise. The installations are a work in progress as new, better versions of programs appear at unpredictable times and installations need to be updated regularly. Sometimes, newer programs are developed that can replace older ones.

My hope is that we will be able to share the installed programs as a community resource, available to all in a public cloud storage bucket. This will make everybody's life easier and will improve reproducibility. What I'm sharing here, is my experience installing the programs listed at [[Scope-and-List-of-Programs]]. Hopefully, you will be able to use the outcome of this process and will not need to do this yourself.

## Cookbook

1. **Considerations and design choices of the installation.** Programs come in different kinds - (a) compiled programs (b) python programs (c) R programs (d) perl programs (e) java programs. For flexibility, it is best to keep all the programs and their libraries separate from the operating system - but outside user directories. We'll install everything on a separate disk, which we'll mount at `/bio/bin`. This means we'll need to make use of $PATH, to make sure the operating system is able to find our programs. To keep the diskspace limited (we need to pay for the space we use, long-term), I'm avoiding **bioconda**.

2. **Compiled programs - precompiled binaries.** The installation of these programs simply consists of downloading the program and putting the file or folder in the right place. From our list, the following programs fall into this category:

>fasttree, pplacer, usearch, diamond, ncbi blast, mothur, uchime, vsearch, tandem repeat finder, guppy, bowtie2, sratoolkit, metabat, fraggenescan, spades, megahit, mash, gblocks, clustalo, muscle

A typical procedure consists of going to website of the program, copying the download link for the binary matching our operating system (linux/unix 64 bits i86), and typing:

`cloud>wget PASTE_DOWNLOAD_LINK`

`cloud>tar -zxf DOWNLOADED_FILE`

Then, you need to inspect the folder and copy the executable files to the /bio/bin folder, or - to keep things organized - subfolders of /bio/bin.

3. **Compiled programs - still needing compilation.** These programs require compilation after download, before they can be run. From our list, the following programs fall into this category:

>mafft, mummer, prodigal, aragorn, idba, crass, maxbin2, bowtie, samtools, bcftools, repeatscout, genometools, minced, recon, hmmer, raxml, pullseq, bedtools2, mcl, cdhit

If the program is on a project page, we need to use `wget` and `tar` to obtain and unpack the code, as above. If the program has a github page, the first step consists of:

`cloud>git clone GITHUB_LINK`

Next, we read the README or INSTALL file. We follow the instructions. Sometimes we're instructed to configure the build environment first:

`cloud>./configure`

Usually, compilation is next:

`cloud>make`

Finally, the executable programs are transferred to their final destination. For this, we will want to point the install script to our custom folder, `/bio/bin`, usually by using the PREFIX parameter:

`cloud>make install --PREFIX=/bio/bin`

4. **Python programs.** Python programs are a joy to install. From our list, the following programs fall into this category:

>checkm, gtdbtk, irep, drep, instrain, concoct, vamb, eukrep, virsorter2, cutadapt, flye, minpath

First we create a virtual environment for the python programs, and activate it:

`cloud>cd /bio/bin`

`cloud>python -m virtualenv python_env`

`cloud>source python_env/bin/activate`

Now, we can install the programs using `pip`. Many python programs depend on certain public python libraries. In some cases, these are installed automatically. In others, you need to manually them yourself, first. For example, for checkm:

`(python_env) cloud>pip3 install numpy`

`(python_env) cloud>pip3 install matplotlib`

`(python_env) cloud>pip3 install pysam`

`(python_env) cloud>pip3 install checkm-genome`

5. **R programs**

6. **Perl programs.** From our list, the following programs fall into this category:

>ANIcalculator, prokka, metaerg, prothint, metaamp, repeatmasker, phyloflash, 

Together, these programs need the following libraries:

>Time::Piece XML::Simple Digest::MD5 Bio::Perl Archive::Extract Bio::DB::EUtilities DBD::SQLite DBI File::Copy::Recursive HTML::Entities LWP::Protocol::https SWISS::Entry SWISS::KW LWP::Simple FindBin JSON Number::Format Statistics::Descriptive File::Slurp MCE::Mutex threads YAML Thread::Queue Math::Utils
 
The Perl libraries needed by these programs can be tricky to install in a custom location. The steps I took consisted of:

`cloud>cpan`

This initializes the perl library manager. Accept all default options. When done, you need to log in and out. After this, you can install the libraries to a custom location using [cpanm](https://metacpan.org/pod/distribution/App-cpanminus/bin/cpanm):

`cloud>cpanm --force --local-lib-contained /bio/bin/perl Time::Piece XML::Simple Digest::MD5 Bio::Perl Archive::Extract Bio::DB::EUtilities DBD::SQLite DBI File::Copy::Recursive HTML::Entities LWP::Protocol::https SWISS::Entry SWISS::KW LWP::Simple FindBin JSON Number::Format Statistics::Descriptive File::Slurp MCE::Mutex threads YAML Thread::Queue Math::Utils`

To let Perl know where it can find its libraries, we can use an environment variable:

`cloud>export PERL5LIB=/bio/bin/perl`
## Scope
This aim is to facilitate the core workflows for microbial ecology data:
1. Processing of amplicon sequencing data
2. Read quality control, assembly, for both short read and long read platforms
3. Creating, classifying and annotating metagenome-assembled-genomes, including for micro-eukaryotes
4. Identifying and classifying contigs associated with phage
5. Multiple sequence alignment and phylogenetic trees
6. Comparative genomics - calling orthologues and paralogues
7. basic searches (blast, hmm. etc)

## Programs

### alignment

* [muscle](https://drive5.com/muscle5/) 3.8.31
* [mafft](https://mafft.cbrc.jp/alignment/software/) 7.490
* [clustalo](http://www.clustal.org/omega/) 1.2.4
* [gblocks](http://molevol.cmima.csic.es/castresana/Gblocks.html) 0.91b

### analysis

* [checkm](https://github.com/Ecogenomics/CheckM/wiki/Installation#how-to-install-checkm) 4.9.2
* [gtdbtk](https://ecogenomics.github.io/GTDBTk/installing/index.html) 1.7
* [fastani](https://github.com/ParBLiSS/FastANI) 1.33
* [anicalculator](https://ani.jgi.doe.gov/html/anicalculator.php) 0.3
* [mash](https://github.com/marbl/Mash) 2.3
* [mummer](https://github.com/mummer4/mummer) 4.0.0
* [irep](https://github.com/christophertbrown/iRep) 1.10
* [drep](https://drep.readthedocs.io/en/latest/installation.html) 3.2.1
* [instrain](https://github.com/MrOlm/instrain) 1.5.5
* [minpath](https://github.com/mgtools/MinPath) 1.6

### annotate

* [prodigal](https://github.com/hyattpd/Prodigal) 2.6.3
* [glimmerhmm](https://ccb.jhu.edu/software/glimmerhmm/) 3.0.4 
* [aragorn](https://www.ansikte.se/ARAGORN/Downloads/) 1.2.41
* [prokka](https://github.com/tseemann/prokka) 1.14.5
* [metaerg](https://github.com/xiaoli-dong/metaerg) 1.2.3
* [prothint](https://github.com/gatech-genemark/ProtHint) 2.6.0
* [antismash](https://docs.antismash.secondarymetabolites.org/install/) 6.0.1

### assembly

* [megahit](https://github.com/voutcn/megahit) 1.2.9
* [spades](https://github.com/ablab/spades#sec2.1) 3.15.3
* [idba](https://github.com/loneknightpy/idba) 1.1.3
* [crass](https://github.com/ctSkennerton/crass) 1.0.1

### binning

* [maxbin](https://sourceforge.net/projects/maxbin2/) 2.2.7
* [fraggenescan](https://sourceforge.net/projects/fraggenescan/files/latest/download) 1.31
* [metabat](https://bitbucket.org/berkeleylab/metabat/downloads/) 2.12.1
* [concoct](https://github.com/BinPro/CONCOCT) 1.1.0
* [vamb](https://github.com/RasmussenLab/vamb) 3.0.3
* [dastool](https://github.com/cmks/DAS_Tool) 1.1.3
* [eukrep](https://github.com/patrickwest/EukRep) 0.6.6
* [virsorter](https://github.com/jiarong/VirSorter2) 2.2.3

### fastq

* [fastqc](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) 0.11.9
* [sratoolkit](https://trace.ncbi.nlm.nih.gov/Traces/sra/sra.cgi?view=software) 2.11.3

### map

* [bbmap](https://sourceforge.net/projects/bbmap/) 38.95
* [bowtie](https://sourceforge.net/projects/bowtie-bio/files/bowtie/1.3.0/) 1.3.1
* [bowtie2](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml) 2.4.4
* [samtools](https://www.htslib.org/download/) 1.14
* [bcftools](https://www.htslib.org/download/) 1.14

### nanopore

* guppy 4.5.4
* [flye](https://github.com/fenderglass/Flye/) 2.9

### repeats

* [tandem repeat finder](http://tandem.bu.edu/trf/trf.html) 4.0.9
* [repeatscout](https://github.com/mmcco/RepeatScout) 1.0.6
* [genometools](http://genometools.org/pub/) 1.6.2
* [minced](https://github.com/ctSkennerton/minced) 0.4.2
* [repeatmasker](http://www.repeatmasker.org/RepeatMasker/) 4.1.2
* [rmblast](http://www.repeatmasker.org/RepeatMasker/) 2.11.0
* ([recon](http://www.repeatmasker.org/RepeatModeler/) 1.08)
* ([repeatmodeler](http://www.repeatmasker.org/RepeatModeler/) 2.02a)

### ribosomal

* [phyloflash](https://github.com/HRGV/phyloFlash/releases) 3.4
* [rrnafinder](https://github.com/xiaoli-dong/rRNAFinder) 1.1.0
* [vsearch](https://github.com/torognes/vsearch) 2.21.0
* [uchime](https://drive5.com/uchime/uchime_download.html) 4.2.40
* [dada2](https://benjjneb.github.io/dada2/index.html) 1.18
* [mothur](https://github.com/mothur/mothur) 1.46.1
* [metaamp](https://github.com/xiaoli-dong/metaamp) 2
* [cutadapt](https://cutadapt.readthedocs.io/en/stable/) 3.5

### search

* [ncbi blast](https://blast.ncbi.nlm.nih.gov/Blast.cgi?CMD=Web&PAGE_TYPE=BlastDocs&DOC_TYPE=Download) 2.12.0
* [diamond](https://github.com/bbuchfink/diamond) 2.0.14
* [hmmer](http://hmmer.org/download.html) 3.3.2 and 2.3.2
* [usearch](https://drive5.com/usearch/download.html) 11.0.667
* [infernal](http://eddylab.org/infernal/) 1.1.4

### trees

* [pplacer](https://github.com/matsen/pplacer) 1.1.a19
* [fasttree](https://microbesonline.org/fasttree/#Install) 2.1.11 SSE3, OpenMP
* [raxml](https://github.com/stamatak/standard-RAxML) 8.2.12

### utilities

* [pullseq](https://github.com/bcthomas/pullseq) 1.0.2
* [bedtools](https://github.com/arq5x/bedtools2) 2.30.0
* [mcl](https://aur.archlinux.org/packages/mcl/) 14.137.1
* [cdhit](https://github.com/weizhongli/cdhit) 4.8.1
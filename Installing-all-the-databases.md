1. **Create the disk**. For the databases we need considerable space, so we create a new disk of 200 Gb and attach it to our compute:

`gcloud compute disks create bio-databases --size 200 --type pd-standard`  
`gcloud compute instances attach-disk COMPUTE_NAME --disk bio-databases`  

Via ssh, on our compute, we format, partition and mount the disk (`/dev/sdc` in the examples below):

`cloud>sudo cfdisk /dev/sdc` (create a new `gpt` table, add a partition, write table to disk)  
`cloud>sudo mkfs.ext4 -m 0 -E lazy_itable_init=0,lazy_journal_init=0,discard /dev/sdc1`  
`cloud>mkdir /bio/databases`  
`cloud>sudo mount -o discard,defaults /dev/sdc1 /bio/databases`  
`cloud>sudo chmod -R a+wX /bio/databases`  

Then, we can add the partition's UUID to `/etc/fstab` to automate the mount whenever we fire up our compute. First, we find out the unique identifier (UUID) of the new partition: 

`cloud>ls -l /dev/disk/by-uuid/`

The, we add it to `/etc/fstab`:

`cloud>sudo nano /etc/fstab`  

After editing with nano, `/etc/fstab` may look something like this:

`# <file system> <dir> <type> <options> <dump> <pass>`  
`# LABEL=root`  
`UUID=331c722c-a6ec-49b5-9e96-0cc0af76b562	/         	ext4      	defaults  	0 1`  
`UUID=82f43bc2-4025-4a42-9ed9-c08edbc75b14       /bio/bin       ext4            rw,suid,dev,exec,auto,nouser,async,nofail       0 2`  
`UUID=ed83f0a8-a35f-4d8a-bc5c-b583caa99c72       /bio/databases	ext4        	rw,suid,dev,exec,auto,nouser,async,nofail	0 2`

2. **Download and install the databases**. There are a few programs that require downloading of databases:

>[antismash](https://docs.antismash.secondarymetabolites.org/install/), [checkm](https://github.com/Ecogenomics/CheckM/wiki/Installation#how-to-install-checkm), [gtdbtk](https://ecogenomics.github.io/GTDBTk/installing/index.html), [metaamp](https://github.com/xiaoli-dong/metaamp), [metaerg](https://github.com/xiaoli-dong/metaerg), [phyloflash](https://github.com/HRGV/phyloFlash/releases)

Warning: The process of downloading all the databases may take many hours.

`cloud>mkdir /bio/databases/antismash`  
`cloud>mkdir /bio/databases/checkm`  
`cloud>mkdir /bio/databases/gtdb`  
`cloud>mkdir /bio/databases/metaamp`  
`cloud>mkdir /bio/databases/metaerg`  
`cloud>mkdir /bio/databases/phyloflash`

`cloud>conda activate antismash`  
`cloud>download-antismash-databases --database-dir /bio/databases/antismash/`  
`cloud>conda deactivate`  

Note that for the following, filenames may change with new releases of checkm and gtdbtk. Note also that gtdbtk also requires setting an environment variable pointing it at its databases (I added this statement to `/bio/bin/profile`, see [[Installing all the programs]]):

`cloud>cd /bio/databases/checkm`  
`cloud>wget https://data.ace.uq.edu.au/public/CheckM_databases/checkm_data_2015_01_16.tar.gz`  
`cloud>tar -zxf checkm_data_2015_01_16.tar.gz`  
`cloud>rm checkm_data_2015_01_16.tar.gz`

`cloud>cd /bio/databases/gtdb`  
`cloud>wget https://data.gtdb.ecogenomic.org/releases/latest/auxillary_files/gtdbtk_data.tar.gz`  
`cloud>tar -zxf gtdbtk_data.tar.gz`  
`cloud>rm gtdbtk_data.tar.gz`  
`cloud>export GTDBTK_DATA_PATH=/bio/databases/gtdb/release202/`

`cloud>cd /bio/databases/metaamp`  
`cloud>wget https://mothur.s3.us-east-2.amazonaws.com/wiki/silva.nr_v138_1.tgz`  
`cloud>tar -zxf silva.nr_v138_1.tgz`  
`cloud>rm silva.nr_v138_1.tgz`
 
To get metaamp to work I also needed to set these symbolic links:

`cloud>ln -s silva.nr_v138_1.align silva.nr.fasta`  
`cloud>ln -s silva.nr_v138_1.tax silva.nr.tax`  
`cloud>ln -s /bio/databases/metaerg /bio/bin/ribosomal/metaamp/bin/database`

`cloud>cd /bio/databases/metaerg`  
`cloud>wget http://ebg.ucalgary.ca/metaerg/db.tar.gz`  
`cloud>tar -zxf db.tar.gz`  
`cloud>rm db.tar.gz`  

`cloud>cd /bio/databases/phyloflash`  
`cloud>phyloFlash_makedb.pl --remote` (asks a question to agree to the silva licencing agreement)  
`cloud>export PHYLOFLASH_DBHOME=/bio/databases/phyloflash/138.1` (Can be added to `/bio/bin/profile`)

3. When all the databases are installed the disk looks like this (`du -d 1 -c -h /bio/databases/`):

`49G	/bio/databases/gtdb`  
`6.0G	/bio/databases/antismash`  
`1.4G	/bio/databases/checkm`  
`8.0G	/bio/databases/phyloflash`  
`6.9G	/bio/databases/metaamp`  
`63G	/bio/databases/metaerg`  
`134G	/bio/databases/`  
`134G	total`
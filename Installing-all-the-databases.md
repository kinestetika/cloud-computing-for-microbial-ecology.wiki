1. **Create the disk**. For the databases we need considerable space, so we create a new disk of 200 Gb and attach it to our compute:

`gcloud compute disks create bio-databases --size 200 --type pd-standard`  
`gcloud compute instances attach-disk COMPUTE_NAME --disk bio-databases`  

Via ssh, on our compute, we format and mount the disk (`/dev/sdc` in the examples below):

`cloud>sudo mkfs.ext4 -m 0 -E lazy_itable_init=0,lazy_journal_init=0,discard /dev/sdc`  
`cloud>mkdir /bio/databases`
`cloud>sudo mount -o discard,defaults /dev/sdc /bio/databases`  
`cloud>sudo chmod -R a+wX /bio/databases`  

Then, we can add the partition's UUID to `/etc/fstab` to automate the mount whenever we fire up our compute.

`cloud>blkid` (for the new partition's UUID to be listed, may be necessary to restart the compute)  
`cloud>sudo nano /etc/fstab`  

2. **Donwload and install the databases**. There are a few programs that require downloading of databases:

>[antismash](https://docs.antismash.secondarymetabolites.org/install/), [checkm](https://github.com/Ecogenomics/CheckM/wiki/Installation#how-to-install-checkm), [gtdbtk](https://ecogenomics.github.io/GTDBTk/installing/index.html), [metaamp](https://github.com/xiaoli-dong/metaamp), [metaerg](https://github.com/xiaoli-dong/metaerg), [phyloflash](https://github.com/HRGV/phyloFlash/releases), [prokka](https://github.com/tseemann/prokka)

`cloud>mkdir /bio/databases/antismash`  
`cloud>mkdir /bio/databases/checkm`  
`cloud>mkdir /bio/databases/gtdb`  
`cloud>mkdir /bio/databases/metaamp`  
`cloud>mkdir /bio/databases/metaerg`  
`cloud>mkdir /bio/databases/phyloflash`

`cloud>conda activate antismash`  
`cloud>download-antismash-databases --database-dir /bio/databases/antismash/` 
`cloud>conda deactivate`  
 


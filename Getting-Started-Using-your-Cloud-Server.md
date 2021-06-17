This tutorial assumes you have completed [[Firing up your own Cloud Server]], including logging in using **ssh**.

## Cookbook

1. **Prepare the shell/bash environment**. First, make sure the programs and databases are available at `/bio/bin` and `/bio/databases`:

`cloud>ls /bio/bin`  
`cloud>ls /bio/databases`

Then, set all the environment variables including `$PATH`:

`cloud>source /bio/bin/profile`

2. **Test the webserver**. Make sure the folder `~/public_html` exists, and if not create and configure it:

`cloud>ls ~`  
`cloud>mkdir ~/public_html`  
`cloud>chmod o+x ~/public_html`  
`cloud>chmod -R o+r ~/public_html`  

In the web browser on your personal/work/local computer, navigate to `http://MY-EXTERNAL-IP-ADDRESS/~MY-GCLOUD-USERNAME/` (For example, http://139.25.120.30/~marc_google_com/. You should see an empty folder. Later, you can copy result files into this folder for download or inspection.

3. **Configure `sra-toolkit` for rapid access to the short read archive on gcloud**. See also [this background info](https://www.ncbi.nlm.nih.gov/sra/docs/sradownload/).

`cloud>vdb-config -i` (and follow instructions [here](https://github.com/ncbi/sra-tools/wiki/03.-Quick-Toolkit-Configuration))

4. If you would like to use **python programs**, you need to activate the python virtual environment:

`cloud>source /bio/bin/python_env/bin/activate`

When you're done you can deactivate the environment by typing `deactivate`.

5. If you would like to use **antismash**, you need to activate the conda environment:

`cloud>conda activate antismash` (and when you're done `conda deactivate`).

6. **Move your data to your server**. You may want to add a hard drive to your server for your data first...  on your home/work/local computer type, to create a fast disk named `data`, type:

`>gcloud compute disks create data --size 500 --type pd-ssd`  
`>gcloud compute instances attach-disk MY-SERVER-NAME --disk data`

And continue on your server, check out if the disk has actually been attached, and then partition and format it. Assuming the new disk has been added as`/dev/sdd`:

`cloud>lsblk`  
`cloud>sudo cfdisk /dev/sdd` (create a new `gpt` partition table with one partition, write table and quit)  
`cloud>sudo mkfs.ext4 -m 0 -E lazy_itable_init=0,lazy_journal_init=0,discard /dev/sdd1`

Mount the new disk:

`cloud>mkdir ~/data`
`cloud>sudo mount -o discard,defaults /dev/sdd1 YOUR-HOME-FOLDER/data`

Now you can use `scp` to zap your data over. It saves a lot of time to first gzip your data files before transferring. From the computer or server that contains your data:

`>scp -i ~/.ssh/SSH-KEY-FILE -o UserKnownHostsFile=/dev/null MY-DATA-FILE.gz MY-GCLOUD-USERNAME@34.71.43.181:data`

**Tip**: For gzipping and gunzipping your data, use `pigz` instead of `gzip`, man page [here](https://linux.die.net/man/1/pigz). This is much faster.

**Tip**: For higher speed access to your data, add a local solid state drive to your server. This can be done with the option `--local-ssd`, when you create the server. If you do this, your data disk (see above) can be 'pd-standard' instead of `pd-ssd`. After transferring the data to your server, copy it from data to your local ssd, perform your analyses, and when done, copy the results back to your data disk. Note that you need to format and mount the local ssd just like you need to do for your regular data disk. This is especially worthwhile when performing read quality control and/or read mapping operations.

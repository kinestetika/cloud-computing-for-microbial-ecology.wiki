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

3. **Configure `sra-toolkit` for rapid access to the short read archive on gcloud**.

`cloud>vdb-config -i` (and follow instructions [here](https://github.com/ncbi/sra-tools/wiki/03.-Quick-Toolkit-Configuration)

4. If you would like to use **python programs**, you need to activate the python virtual environment:

`cloud>source /bio/bin/python_env/bin/activate`

When you're done you can deactivate the environment by typing `deactivate`.

5. If you would like to use **antismash**, you need to activate the conda environment:

`cloud>conda activate antismash` (and when you're done `conda deactivate`).

6. **Move your data to your server**. 
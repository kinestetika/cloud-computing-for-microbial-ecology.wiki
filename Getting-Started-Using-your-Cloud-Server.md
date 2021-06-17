## Cookbook

1. **Prepare the shell/bash environment**. First, make sure the programs and databases are available at `/bio/bin` and `/bio/databases`:

`cloud>ls /bio/bin`  
`cloud>ls /bio/databases`

Then, set all the environment variables including `$PATH`:

`cloud>source /bio/bin/profile`

2. **Test the webserver**. Make sure the folder `~/public_html` exists, and if not create and configure it:

`cloud>ls ~`



1. Configure `sra-toolkit` for rapid access to the short read archive on Google cloud.
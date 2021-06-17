You can start your own bioinformatics cloud server using images from this project's open-access storage on gcloud. This section assumes you have completed [[Getting started with Google Cloud]].

## Cookbook

1. **Retrieve the images from cloud storage**. You need three disk-images, one for the operating system ("central metabolism"), one for the programs ("bio-bin", see [[Scope and list of Programs]]) and one for the databases ("bio-databases"). These images are public and free to download and use, as long as your cloud project is located in North America. Making use of the Google cloud API, type:

`>gcloud compute images create central-metabolism --source-uri=gs://7bb/cloud_resources/central-metabolism-6.tar.gz`  
`>gcloud compute images create bio-bin --source-uri=gs://7bb/cloud_resources/bio-bin-2.tar.gz`  
`>gcloud compute images create bio-databases --source-uri=gs://7bb/cloud_resources/bio-databases-2.tar.gz`

If you would like to learn how to create those images yourself, check out the pages on [[Installing the Operating System]], [[Installing all the Programs]] and [[Installing all the Databases]].

2. **Create the hard-drives from two of the images**. You need to create hard-drives for `bio-bin` and `bio-databases`. For the operating system, a disk will be created automatically when you create the actual compute. You can find MY-PROJECT-ID on your dashboard at [cloud.google.com](http://cloud.google.com). It consists of your project's name, followed by a dash and some digits.

`>gcloud compute disks create bio-bin --image=bio-bin --image-project=MY-PROJECT-ID –type=pd-standard`  
`>gcloud compute disks create bio-databases --image=bio-databases --image-project=MY-PROJECT-ID –type=pd-standard`

3. **Create the compute**. You can choose the machine type (`e2-standard-16`) in the line below according to your needs.

`>gcloud compute instances create central-metabolism-revived --image-project=MY-PROJECT-ID --image central-metabolism --machine-type e2-standard-16 --tags=webserver --disk=name=bio-bin,auto-delete=no --disk=name=bio-databases,auto-delete=no`  

4. **Login to your compute with ssh**. Note that when you create your compute in the previous command, gcloud will provide you with EXTERNAL-EMAIL-ADDRESS, the external IP address of your cloud server. MY-GCLOUD-USERNAME is based on your gmail address. If your gmail address is "name@gmail.com", MY-GCLOUD-USERNAME is "name_gmail_com".

`>ssh -i ~/.ssh/YOUR_SSH_KEY_FILE -o UserKnownHostsFile=/dev/null MY-GCLOUD-USERNAME@EXTERNAL-IP-ADDRESS`

It's as simple as that! Now you can upload your data to your server and start playing. You could create a simple script to execute the first five commands for convenience. Together, they can take up to 45 min to complete. You only need to do this once. While you're working on your data, you may keep your compute alive. Only when you're done, you would delete the disks.
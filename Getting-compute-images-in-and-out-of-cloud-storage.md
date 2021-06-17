You can start your own bioinformatics cloud server using images from this project's open-access storage on gcloud. This section assumes you have completed [[Getting started with Google Cloud]].

## Retrieving ready-to-use images from gcloud storage

1. **Retrieve the images from cloud storage**. You need three disk-images, one for the operating system ("central metabolism"), one for the programs ("bio-bin") and one for the databases ("bio-databases"). These images are public and free to download and use, as long as your cloud project is located in North America. Making use of the Google cloud API, type:

`>gcloud compute images create central-metabolism --source-uri=gs://7bb/cloud_resources/central-metabolism-6.tar.gz`  
`>gcloud compute images create bio-bin --source-uri=gs://7bb/cloud_resources/bio-bin-2.tar.gz`  
`>gcloud compute images create bio-databases --source-uri=gs://7bb/cloud_resources/bio-databases-2.tar.gz`

2. **Create the hard-drives from two of the images**. You need to create hard-drives for `bio-bin` and `bio-databases`. For the operating system, a disk will be created automatically when you create the actual compute.

`>gcloud compute disks create bio-bin --image=bio-bin --image-project=YOUR-PROJECT-ID –type=pd-standard`  
`>gcloud compute disks create bio-databases --image=bio-databases --image-project=YOUR-PROJECT-ID –type=pd-standard`

3. **Create the compute**. You can choose the machine type (`e2-standard-16`) in the line below according to your needs.

`>gcloud compute instances create central-metabolism-revived --image-project=YOUR-PROJECT-ID --image central-metabolism --machine-type e2-standard-16 --tags=webserver --disk=name=bio-bin,auto-delete=no --disk=name=bio-databases,auto-delete=no`  

4. **Login to your compute with ssh**. Note that when you create your compute in the previous command, gcloud will provide you with the external IP address.

`>ssh -i ~/.ssh/YOUR_SSH_KEY_FILE -o UserKnownHostsFile=/dev/null YOUR-EMAIL@EXTERNL-IP-ADDRESS`

It's as simple as that! Now you can upload your data to your server and start playing. You could create a simple script to execute the first five commands for convenience. Together, they can take up to 45 min to complete. You only need to do this once. While you're working on your data, you may keep your compute alive. Only when you're done, you would delete the disks.

## Saving your own images in your own cloud storage

If you decide to install more programs or databases, you can create new images for long-term storage, so that you can save your modifications and later reuse them.

1. On your gcloud dashboard, navigate to **cloud storage** and create a new bucket. Accept all the default options to create it.
2. Click on your new bucket and go to the permissions tab. There will be a member that looks something like "598383876633@cloudbuild.gserviceaccount.com". Copy this email address to the clipboard.
3. On your local/home/work computer, grant permissions needed to save your project's compute images in your bucket:

`gcloud projects add-iam-policy-binding YOUR_PROJECT_ID --member=serviceAccount:COPY_PASTED_EMAIL_ADDRESS –role='roles/storage.admin'`

If you would like to make your bucket public:

`>gsutil iam ch allUsers:objectViewer gs://BUCKET_NAME`

4. Log out of your compute instance, unmount any attached disks and stop your compute instance. Create an image of your instance:

`>gcloud compute disks snapshot YOUR_INSTANCE_OR_DISK_NAME`

You will get a message with a SNAPSHOT_ID

`>gcloud compute images create IMAGE_NAME --source-snapshot SNAPSHOT_ID`

Now you can save the image to your bucket:

`>gcloud compute images export --destination-uri gs://BUCKET_NAME/IMAGE_NAME.tar.gz --image IMAGE_NAME`


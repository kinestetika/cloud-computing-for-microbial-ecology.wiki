## Saving your own images in your own cloud storage

If you decide to install more programs or databases, you can create new images for long-term storage, so that you can save your modifications and later reuse them. Cloud storage buckets are the cheapest form of storage available.  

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
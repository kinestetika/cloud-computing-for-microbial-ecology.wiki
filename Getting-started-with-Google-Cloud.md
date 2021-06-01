One nice thing about Google cloud is that you receive $300 of credits to get started. That means you can explore if the cloud is something for you and learn to find your way around. The other nice aspect of using gcloud is that NCBI's Sequence Read Archive is hosted on gcloud and that you get rapid access to those data. The disadvantage of gcloud is that you only get access to limited compute resources for free, enough for small projects, but not scalable to large projects.

## Cookbook

1. Go to [[cloud.google.com]], create an account.
2. Find your way to the dashboard and create a *project* for your microbial ecology work. While creating your *project*, you also get to choose your location/datacenter. You can pick one that is close to you, geographically, so you can have a speedy connection to your cloud server.
3. Install the [Google Cloud SDK](https://cloud.google.com/sdk/docs/install) on your own computer. This toolkit provides command-line control over all your cloud resources.
4. You will need to connect to your cloud server using *ssh*. To do that you need to create a pair of ssh keys and attach them to your project. For windows, you can find instructions [here](https://phoenixnap.com/kb/generate-ssh-key-windows-10). For linux (if directory `~/.ssh` does not exist you first need to create it: `mkdir ~/.ssh`):

`>ssh-keygen -f ~/.ssh/google_cloud`

5. To enable ssh login on gcloud and share your public key with your gcloud project, use the Google Cloud SDK (note that on Windows your public ssh key may be in a different location than `~/.ssh/google_cloud.pub`) as follows:

`>gcloud compute project-info add-metadata --metadata enable-oslogin=TRUE`

`>gcloud compute instances add-iam-policy-binding k-strategy --member=user:YOUR_GCLOUD_USERNAME –role=roles/compute.osAdminLogin`

`>gcloud compute os-login ssh-keys add --key-file=~/.ssh/google_cloud.pub`



 
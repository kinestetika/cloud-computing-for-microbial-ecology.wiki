One nice thing about **gcloud** is that you receive $300 of credits to get started. That means you can explore if the cloud is something for you and learn to find your way around. The other nice aspect of **gcloud** is that NCBI's Sequence Read Archive (SRA) is hosted on gcloud and that you get speedy access to that resource. The disadvantage of **gcloud** is that you only get access to limited compute resources for free, enough for small projects, but not scalable to large projects.

## Cookbook

1. Go to [cloud.google.com](cloud.google.com), create an account.
2. Find your way to the dashboard and create a *project* for your microbial ecology work. While creating your *project*, you also get to choose your location/datacenter. You can pick one that is close to you, geographically, so you can have a speedy connection to your cloud server.
3. Install the [Google Cloud SDK](https://cloud.google.com/sdk/docs/install) on your local/home/work computer. This toolkit provides command-line control over all your cloud resources. Don't forget to initialize it after installation:

`>./google-cloud-sdk/bin/gcloud init'
 
4. You will want to connect to your cloud server using *ssh*. To do that you need to create a pair of ssh keys and attach them to your project. For windows, you can find instructions [here](https://phoenixnap.com/kb/generate-ssh-key-windows-10). For linux (if directory `~/.ssh` does not exist you first need to create it: `mkdir ~/.ssh`):

`>ssh-keygen -f ~/.ssh/google_cloud`

5. To enable ssh login on gcloud and share your public key with your gcloud project, use the Google Cloud SDK (note that on Windows your public ssh key may be in a different location than `~/.ssh/google_cloud.pub`) as follows:

`>gcloud compute project-info add-metadata --metadata enable-oslogin=TRUE`

`>gcloud compute instances add-iam-policy-binding k-strategy --member=user:YOUR_GCLOUD_USERNAME –role=roles/compute.osAdminLogin`

`>gcloud compute os-login ssh-keys add --key-file=~/.ssh/google_cloud.pub`

6. It is quite convenient to equip your cloud server (see below) with a webserver. Some programs provide web pages or images as output. With a webserver, you will be able to view the results without transferring them first to your local/home/work computer. Also, you will be able to easily share large files with your collaborators. To make this possible, you need to configure your project's firewall to give http access to your server:

`>gcloud compute firewall-rules create http --direction ingress --action allow --target-tags webserver -rules TCP:80`
 
6. Use the SDK to create your first *compute instance*. The *compute instance* is the actual server. 

One nice thing about **gcloud** is that you receive $300 of credits to get started (at this moment). These credits expire after 90 days. That means you can explore if the cloud is something for you and learn to find your way around. Another nice aspect of **gcloud** is that NCBI's Sequence Read Archive (SRA) is hosted on gcloud and that you get speedy access to that resource. Another nice aspect is the amount of documentation available. One disadvantage of **gcloud** is that you only get access to limited compute resources for free, enough for small projects, but not scalable to large projects. One final disadvantage of gcloud is that it is very versatile and therefore you can get lost in all the available options and possibilities.

## To get started on Google Cloud, proceed as follows:

1. **Create an account** at [cloud.google.com](http://cloud.google.com).
2. **Create a new *project* for your microbial ecology work** by clicking on the arrow next to **My First Project** in the blue bar. While creating your *project*, you also get to choose your location/datacenter. For free access to the resources of my project, choose a location in North America. If those resources are not important to you. you can pick one that is close to you, geographically, so you can have the most speedy connection to your cloud server.
3. **Install the [Google Cloud SDK](https://cloud.google.com/sdk/docs/install)** on your local/home/work computer. This toolkit provides command-line control over all your cloud objects.
 
4. **Create a ssh key pair**. You will want to connect to your cloud server using *ssh*. To do that you need to create a pair of ssh keys and attach them to your project. For windows, you can find instructions [here](https://phoenixnap.com/kb/generate-ssh-key-windows-10). For linux:

`>ssh-keygen -f ~/.ssh/google_cloud`

>**Beginners:** You only need to type this command from `ssh-keygen` onward. The `>` designates the shell prompt, and can look different on your computer.  If the directory `~/.ssh` does not exist, you first need to create it: `>mkdir ~/.ssh`. Note that "~" is a shortcut for your home directory. There are many tutorials for learning to use the command-line in linux. Read for example [this](https://linuxforbeginners.blogspot.com/2013/01/tilde-command-in-linux.html) if this is all news for you. There are many tutorials on line on linux basics - I do assume some basic knowledge.

5. **Enable ssh access on gcloud**.To enable ssh login on gcloud and share your public key with your gcloud project, use the Google Cloud SDK (note that on Windows your public ssh key may be in a different location than `~/.ssh/google_cloud.pub`) as follows:

`>gcloud compute project-info add-metadata --metadata enable-oslogin=TRUE`

`>gcloud compute instances add-iam-policy-binding k-strategy --member=user:MY_GCLOUD_USERNAME --role=roles/compute.osAdminLogin`

Here, MY_GCLOUD_USERNAME may be something like "myname@gmail.com".

`>gcloud compute os-login ssh-keys add --key-file=~/.ssh/google_cloud.pub`

6. **Configure your project's firewall for HTTP access to your servers**. The cloud server I created for this project has a webserver. Some programs provide web pages or images as output. With a webserver, you will be able to view the results without transferring them first to your local/home/work computer. Also, you will be able to easily share large files with your collaborators. To make this possible, you need to configure your project's firewall to give HTTP access to your server:

`>gcloud compute firewall-rules create http --direction ingress --action allow --target-tags webserver --rules TCP:80`
 
Now, you are ready to fire up your own cloud server, see [[Firing Up Your Own Cloud Server]].
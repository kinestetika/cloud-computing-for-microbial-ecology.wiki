# Getting started with Compute Canada Cloud

First you need to obtain a Compute Canada account - these are available to all primary investigators at Canadian universities. After that, you can request access to cloud services, following instructions [here](https://docs.computecanada.ca/wiki/Cloud). I got allocated up to 5 instances, up to 80 virtual CPUs (threads), up to 300Gb RAM, up to 10 volumes, up to 10 snapshots and up to 5Tb disk storage. That is a lot more than you start out with at Google Cloud, and for free! Unfortunately, this service is only available to Canadian PIs.

Once access has been organized, create an ssh key pair:

`>ssh-keygen -f ~/.ssh/ccc_cloud`

Following instructions [here](https://docs.computecanada.ca/wiki/Cloud_Quick_Start) import your public key into the Compute Canada environment. After that, following instructions on the same page, create your first compute instance via the open-stack dashboard, associate it with a public IP address, configure the firewall (add a rule providing ssh access from your home/work/local computer) and login (for an ubuntu image):

`>ssh -i .ssh/ccc_cloud ubuntu@PUBLIC-IP-ADDRESS`


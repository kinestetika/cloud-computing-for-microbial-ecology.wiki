# Getting started with Compute Canada Cloud

First you need to obtain a Compute Canada account - these are available to all primary investigators at Canadian universities. After that, you can request access to cloud services, following instructions [here](https://docs.computecanada.ca/wiki/Cloud). I got allocated up to 5 instances, up to 80 virtual CPUs (threads), up to 300Gb RAM, up to 10 volumes, up to 10 snapshots and up to 5Tb disk storage. That is a lot more than you start out with at Google Cloud, and for free! Unfortunately, this service is only available to Canadian PIs.

Once access has been organized, create an ssh key pair:

`>ssh-keygen -f ~/.ssh/ccc_cloud`

Following instructions [here](https://docs.computecanada.ca/wiki/Cloud_Quick_Start) import your public key into the Compute Canada environment. After that, following instructions on the same page, create your first compute instance via the open-stack dashboard, associate it with a public IP address, configure the firewall (add a rule providing ssh access from your home/work/local computer) and login (for an ubuntu image):

`>ssh -i .ssh/ccc_cloud ubuntu@PUBLIC-IP-ADDRESS`

Unfortunately, Compute Canada lacks an arch linux image. To create one, follow instructions [here](https://wiki.archlinux.org/title/Arch_Linux_on_a_VPS#Official_Arch_Linux_cloud_image) and [here](https://gitlab.archlinux.org/archlinux/arch-boxes), with the latest arch cloud image located [here](https://mirror.pkgbuild.com/images/latest/). First, use the dashboard to create a new 10 Gb volume on Compute Canada Cloud, and attach it to the running Ubuntu instance. It will appear as `/dev/vdc`. Then: 

`ubuntu>lsblk`  
`ubuntu>curl -O https://mirror.pkgbuild.com/images/latest/Arch-Linux-x86_64-cloudimg-20210619.26314.qcow2`  (with the current URL copied from above)  
`ubuntu>sudo apt-get update`  
`ubuntu>sudo apt-get install qemu-utils`  
`ubuntu>sudo qemu-img convert -f qcow2 -O raw Arch-Linux-x86_64-cloudimg-20210619.26314.qcow2 /dev/vdc`  

Next, mount `/dev/vdc2` and you will find the typical contents of an arch linux operating system. Unmount, detach the volume from the image using the dashboard, edit it to set it to "bootable". Use the dashboard to fire up a new instance from the newly created volume. You can now access it via ssh from your Ubuntu image, to make sure it is working well. First you need to copy over your ssh key file from your home/office/local computer:

`>scp -i .ssh/ccc_cloud .ssh/ccc_cloud ubuntu@PUBLIC-IP-ADDRESS:~` 
`ubuntu>ssh -i ccc_cloud arch@INTERNAL-IP-ADDRESS-ARCH-INSTANCE`

If all goes well, you find yourself at `arch>`.


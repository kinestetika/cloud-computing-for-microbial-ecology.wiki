# Getting started with Compute Canada Cloud

First you need to obtain a Compute Canada account - these are available to all primary investigators at Canadian universities. After that, you can request access to cloud services, following instructions [here](https://docs.computecanada.ca/wiki/Cloud). I got allocated up to 5 instances, up to 80 virtual CPUs (threads), up to 300Gb RAM, up to 10 volumes, up to 10 snapshots and up to 5Tb disk storage. That is a lot more than you start out with at Google Cloud, and for free! Unfortunately, this service is only available to Canadian PIs.

Once access has been organized, create an ssh key pair:

`>ssh-keygen -f ~/.ssh/ccc_cloud`

Following instructions [here](https://docs.computecanada.ca/wiki/Cloud_Quick_Start) import your public key into the Compute Canada environment. After that, following instructions on the same page, create your first compute instance via the open-stack dashboard, associate it with a public IP address, configure the firewall (add a rule providing ssh access from your home/work/local computer) and login (for an ubuntu image):

`>ssh -i .ssh/ccc_cloud ubuntu@PUBLIC-IP-ADDRESS`

Unfortunately, Compute Canada lacks an arch linux image. To create one, follow instructions [here](https://wiki.archlinux.org/title/Arch_Linux_on_a_VPS#Official_Arch_Linux_cloud_image) and [here](https://gitlab.archlinux.org/archlinux/arch-boxes), with the latest arch cloud image located [here](https://mirror.pkgbuild.com/images/latest/). First, use the dashboard to create a new 20 Gb volume on Compute Canada Cloud, and attach it to the running Ubuntu instance. It will appear as `/dev/vdc`. Then: 

`ubuntu>lsblk`  
`ubuntu>curl -O https://mirror.pkgbuild.com/images/latest/Arch-Linux-x86_64-cloudimg-20210619.26314.qcow2`  (with the current URL copied from above)  
`ubuntu>sudo apt-get update`  
`ubuntu>sudo apt-get install qemu-utils`  
`ubuntu>sudo qemu-img convert -f qcow2 -O raw Arch-Linux-x86_64-cloudimg-20210619.26314.qcow2 /dev/vdc`  

Next, mount `/dev/vdc2` and you will find the typical contents of an arch linux operating system. Unmount, detach the volume from the image using the dashboard, edit it to set it to "bootable". Use the dashboard to fire up a new instance from the newly created volume - I called it `test-arch`. You can now access `test-arch` via ssh from your Ubuntu image, to make sure it is working well. First you need to copy over your ssh key file from your home/office/local computer:

`>scp -i .ssh/ccc_cloud .ssh/ccc_cloud ubuntu@PUBLIC-IP-ADDRESS:~`  
`ubuntu>ssh -i ccc_cloud arch@INTERNAL-IP-ADDRESS-ARCH-INSTANCE`

If all goes well, you find yourself at `arch>`. You can now delete/terminate the Ubuntu instance, associate your public IP address to the arch linux instance and login to the arch linux instance from your home/work/local computer:

`>ssh -i .ssh/ccc_cloud -o UserKnownHostsFile=/dev/null arch@PUBLIC-IP-ADDRESS`  

Next, update arch and add the needed packages:

`arch>sudo pacman -Syu`  
`arch>sudo pacman -S base-devel rsync git wget python-pip python-virtualenv unzip zip boost cpanminus fig2dev gnuplot graphviz xerces-c pigz r tk ruby gawk ncurses python-h5py nano python jre-openjdk ruby cairo pango gsl jdk-openjdk glpk qemu python-openstackclient libguestfs apache`  

I also wanted to download the images of `/bio/bin` and `/bio/databases` from my Google Cloud Storage bucket, so I needed to install google-cloud sdk:

`arch>mkdir AUR; cd AUR`  
`arch>git clone https://aur.archlinux.org/google-cloud-sdk.git`  
`arch>makepkg`  
`arch>ls; sudo pacman -U google-cloud-sdk-348.0.0-1-x86_64.pkg.tar.zst` (or whatever the current version is)  
`arch>cd /mnt`  
`arch>gsutil cp gs://7bb/cloud_resources/bio-bin-2.tar.gz .`  
`arch>gsutil cp gs://7bb/cloud_resources/bio-databases-2.tar.gz .`  

Then I unzipped and untarred these files and wrote them, created a volume for them and wrote the images to the volumes. 

For this I used the `openstack` commands, as explained [here](https://docs.computecanada.ca/wiki/OpenStack_Command_Line_Clients). Note that I first copied the def-mstrous-dev-openrc.sh file to the arch image/instance, to be able to run these commands from the image.

`arch>openstack volume create --size 40 bio-bin`  
`arch>openstack server add volume test-arch bio-bin` (it becomes visible as /dev/vdc)   
`arch>openstack volume create --size 200 bio-databases`  
`arch>openstack server add volume test-arch bio-databases` (it becomes visible as /dev/vdd)  
`arch>sudo qemu-img convert -f raw -O raw bio-bin-2.raw /dev/vdc`  
`arch>sudo qemu-img convert -f raw -O raw bio-databases-2.raw /dev/vdd`  

Then, I mounted these volumes at their desired mountpoints and updated fstab for future ease of use:

`arch>sudo mkdir /bio`  
`arch>sudo mkdir /bio/bin`  
`arch>sudo mkdir /bio/databases`  
`arch>sudo mount -o discard,defaults /dev/vdd1 /bio/databases`  
`arch>sudo mount -o discard,defaults /dev/vdc1 /bio/bin`  
`arch>ls -l /dev/disk/by-uuid/`  
`arch>sudo nano /etc/fstab`

After edits, fstab looks like this:

...

To install all programs and databases from scratch, you can use the installation bash scripts in this github project, which will install all the programs for you.

Finally, configure - as explained [here](https://docs.computecanada.ca/wiki/Creating_a_Webserver_on_CC-Cloud) - and start up the webserver:

`arch>nano /etc/httpd/conf/httpd.conf`  
`arch>mkdir ~/public_html`  
`arch>systemctl start httpd.service`  
`arch>systemctl enable httpd.service`  

Don't forget to add a new firewall rule to your security group using the dashboard - to enable http access to your server.

Finally, stop the `test-arch` server and create an image for future use, using openstack on your home/work/local computer:

`>openstack image create --disk-format qcow2 --min-disk 10 --min-ram 4000 --volume arch-image --public --project-domain 7bb arch-linux`  

As you can see, my image is public so you should be able to use it...

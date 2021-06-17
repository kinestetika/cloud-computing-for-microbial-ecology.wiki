1. **Create your first *compute instance***, using the SDK. The *compute instance* is the actual server:

`>gcloud compute instances create arch-image --image-project=arch-linux-gce --image-family=arch --machine-type e2-medium --boot-disk-size=20G --boot-disk-type=pd-standard --tags=webserver`

This command tells **gcloud** to do the following: First, it specifies what *image* to use to create your server. An *image* is equivalent to the hard drive of your local/home/work computer, which contains, most importantly, the operating system. The image I use here is a public image initialized with an [Arch linux](https://archlinux.org/) distribution [customized for use on **gcloud**](https://github.com/GoogleCloudPlatform/compute-archlinux-image-builder). Images for other linux distributions, such as Ubuntu, are also available. I use arch linux because it is easy to work with and very well documented. You can find a list of available images by typing `>gcloud compute images list`.

Next, the command specifies the actual machine used for the server. You can find a list of available machine types [here](https://cloud.google.com/compute/docs/machine-types). As a non-paying user, you only have access to limited resources. For `n1-standard` machine types, `n1-standard-16` is the biggest. It only has 8 hyper-threaded cores (16 threads). The bigger the machine, the more costly it is to run. `e2-medium` has 2 cores (4 threads) and costs $0.033 per h. This machine is small, but more than sufficient for setting things up.

Next, the command specifies the size and type of the hard disk used. The arch linux images itself is <10Gb small, but since we will add some additional functionality to it, it is best to have some space to grow. For disk types, a list of available types is provided [here](https://cloud.google.com/compute/docs/disks/) `pd-standard` is a standard hard drive, currently costing $0.04 per Gb per month.

Finally, we tag this *compute instance* as `webserver`, which tells your project's firewall that it should allow HTTP traffic to it, as explained above.

After the server is completed, **gcloud** will tell you the external IP address of your server, which you will need to login with ssh.  

2. **Log into your server using ssh**:

`>ssh -i ~/.ssh/google_cloud -o UserKnownHostsFile=/dev/null MY_GCLOUD_USER_ID@EXTERNAL_IP_ADDRESS`

The `-i` option points to the file with your private ssh key. The `-o` option bypasses the user known hosts file, avoiding your ssh program to panic because of the way **gcloud** recycles IP addresses. MY_GCLOUD_USER_ID is different from your gcloud user name. For example, when your **gcloud** username is "myname@gmail.com", you should use "myname_gmail_com" here.

3. **Replace the pacman mirrorlist**. Pacman is the arch linux package manager. The mirrorlist is a list of servers that provide the arch linux packages. I noticed that there is a problem with the mirrorlist of the arch linux image on gcloud. It needs to be replaced to be able to continue. On your local/home/work computer, open a simple text editor and copy/paste:
***
`Server = http://mirror.csclub.uwaterloo.ca/archlinux/$repo/os/$arch`

`Server = http://mirror2.evolution-host.com/archlinux/$repo/os/$arch`

`Server = http://mirror.its.dal.ca/archlinux/$repo/os/$arch`
***
 
Save the text file as "mirrorlist".

Transfer the file to your cloud server:

`>scp -i ~/.ssh/google_cloud path/to/mirrorlist MY_GCLOUD_USER_ID@EXTERNAL_IP_ADDRESS:~`

And on the cloud server, move it where pacman expects it:

>**Beginners:** You only need to type the command from `sudo` onward - I use `gcloud>` as the prompt here to indicate that this is **not** your local/home/work computer.

`gcloud>sudo mv /etc/pacman.d/mirrorlist /etc/pacman.d/mirrorlist.back`

`gcloud>sudo mv mirrorlist /etc/pacman.d/`

4. **Update the system**. For arch linux, this is done with a package manager called [pacman](https://wiki.archlinux.org/title/Pacman). Other linux distros use different package managers (for example, Ubuntu uses apt). `sudo` is explained [here](https://wiki.archlinux.org/title/Sudo) and works out of the box on this distro. No root password is set, so no need to enter any password:

`gcloud>sudo pacman -Syu`

You can simply press enter on any questions you get, as the default answer is always the best one.

5. **Install packages needed for the webserver and to support some of the programs we will use.** If you have issues with "unknown trust" or invalid keys, the [arch linux wiki](https://wiki.archlinux.org/title/Pacman#Signature_from_%22User_%3Cemail@example.org%3E%22_is_unknown_trust,_installation_failed) provides a couple of solutions. One undocumented solution is to edit the pacman mirrorlist file, as some mirrors apparently contain compromised packages. If you comment them out, that can solve the problem. After you edit the mirrorlist, you may need to run `sudo pacman -Sc` to purge any compromised packages that are still cached. 

`gcloud>sudo pacman -S base-devel nano python tk curl r jre-openjdk ruby cuda cairo pango python-pip python-virtualenv zip unzip gsl jdk-openjdk python-h5py graphviz xerces-c pigz git apache cpanminus glpk gnuplot`

6. **Enable and start the webserver**. For arch linux:

`gcloud>mkdir ~/public_html`

`gcloud>chmod o+x ~/public_html`

`gcloud>chmod -R o+r ~/public_html`

`gcloud>sudo systemctl start httpd.service`

`gcloud>sudo systemctl enable httpd.service`

`gcloud>sudo systemctl status httpd.service`
Welcome to the cloud-computing-for-microbial-ecology wiki!

## The cloud life cycle
On the cloud, when you start a new analysis, you use an *image* to start up a virtual computer. The *image* contains the operating system and all the programs you need to do your analysis. Basically, it contains everything you need to be productive. To this virtual computer, you connect a virtual hard drive and upload your data to it. You connect with ssh, and perform your analysis. When you're done, you download the results and delete the virtual computer. If you made any changes to the programs, perhaps you updated a program to a later version or did some troubleshooting, you also save a new version of the *image*, so that your image is ready for your next project.

**My project shares an open-source ready-to-use image with all the programs you need, up to date, working and installed. Using that, you only need to [type six lines](Firing-Up-Your-Own-Cloud-Server) to get your cloud server up and running, with all [these programs](Scope-and-List-of-Programs) at your fingetips.**

## Costs of using the cloud
Making use of the cloud leads to two kinds of costs: First, there are costs-at-rest caused by storage of your image (and perhaps data). Maintaining an image on cloud storage can cost around $2-$5/month, using cloud storage buckets. When you also store data. these costs may increase to $10-$20 per month. Then, there are costs associated with actually running your virtual computers. Running a workflow for amplicon sequencing data costs a few $. My current estimate is that running a full metagenomic analysis including binning and annotation can cost $100-$200 for NextSeq-sized data. That means that, if you only run these type of projects occasionally, cloud services are more cost-effective than purchasing and maintaining expensive computers. A server or high-end desktop able to process this amount of data would likely cost >$5,000, perhaps as much as $10,000 - $20,000. 
 
##Table of contents
1. [[Getting started with Google Cloud]]
2. [[Getting started with Upcloud]]
3. [[Getting started with Compute Canada Cloud]] 
4. [[Firing Up Your Own Cloud Server]]
5. [[Getting Started Using your Cloud Server]]
6. [[Scope-and-List-of-Programs]]
7. [[Installing the Operating System]]
8. [[Installing all the programs]]
9. [[Installing all the databases]]
10. [[Saving compute images in cloud storage buckets]]


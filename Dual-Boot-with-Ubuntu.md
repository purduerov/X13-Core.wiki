# How to Dual Boot Ubuntu with your current operating system

When I personally dual booted, I just followed guides that I found online. To be honest, these guides are much more helpful and concise than I would be able to create, so I will include a quick overview of the process and then link the guides for each operating system down below.

### Table of Contents
* Quick Overview
* Operating System Specific Guides
    1. [Windows](#Windows)
    2. [Mac](#Mac)
    3. [Linux](#Linux)
 
## Quick Overview

### Backup
Make sure you have a backup of your previous system in case something goes terrible wrong. It's very unlikely that something will go wrong but better safe than sorry.

### UEFI vs Legacy 
You can skip this little history blurb if you want to.

Back in the day all computers used BIOS (Basic Input/Output) with MBR (Master Boot Record). However, during the mid 90's EFI (Extensible Firmware Interface) and later UEFI (Unified Extensible Firmware Interface) were developed to fix the shortcomings of BIOS. In conjunction, GPT (GUID Partition Table) was developed as a replacement for MBR. More info can be found in [this](https://fossbytes.com/uefi-bios-gpt-mbr-whats-difference/) article. In addition, UEFI comes with CSM (compatibility support module) that allows a UEFI to access BIOS type legacy systems. Some detailed issues that arrise from this can be found [here](http://www.rodsbooks.com/efi-bootloaders/csm-good-bad-ugly.html) but this is not important to the task at hand. 

Okay start reading here again.

Whats should you care about? Well your installation process will differ slightly depending on whether you computer uses BIOS or UEFI. First, find out if your computer uses BIOS or UEFI. A helpful article to determine this can be found [here](https://itsfoss.com/check-uefi-or-bios/). The good news is most modern computers use UEFI but if you have an old computer, there is a chance it uses BIOS. Now put this knowledge in you back pocket as it will come in handy when creating a Live USB. 

### Live USB Recommendations
You will need a usb to put the Ubuntu iso onto. Then you will need to turn that boring old usb into a live usb which will allow you to boot off of it. Two good options I have used in the past include the [Universal USB Installer](https://www.pendrivelinux.com/universal-usb-installer-easy-as-1-2-3/) and [Rufus](https://rufus.ie/). It's very important to select that target system as the type you found out previously (BIOS vs UEFI) as this will ensure Ubuntu and Windows will use the same boot scheme, avoiding the possibility of CSM messing things up. Once you install Ubuntu locally on your hardrive, you will no longer need the usb.


### Automatic Partition Resizing vs Manual Partitioning
Once you have successfully booted off the usb, you will find there are two main ways to instal Ubuntu. Manual Partitioning is more difficult but gives you precise control over how Ubuntu will be installed. Most articles recommend this over the Automatic Partition Resizing option. I personally was lazy and went with the Automatic Partition Resizing option. While I did not run into adverse affects, it might be better to manually allocate the ext4 /, swap and ext4 /home individually

Now that you have created the partitions, just follow the rest of the gui install guide instructions and you should be good to go! Make sure to check out the [Quality of Life Wiki Page](https://github.com/purduerov/X13-Core/wiki/Quality-of-Life-Ubuntu-Improvements) for a few qol changes you can make. 

## Windows
The good news is the majority of people dual boot using windows so there are many helpful guides out there. Here are a few:

[Foss Guide](https://itsfoss.com/install-ubuntu-1404-dual-boot-mode-windows-8-81-uefi/)

[It'z Geek Guide](https://www.itzgeek.com/how-tos/linux/ubuntu-how-tos/how-to-install-ubuntu-18-04-lts-bionic-beaver-on-uefi-and-legacy-bios-system.html)

## Mac
I personally have not dual booted macs before but here are two potentially useful articles to follow:

[Lifewire Article that give a good overview of the process](https://www.lifewire.com/dual-boot-linux-and-mac-os-4125733)

[Linux Newbie Guide giving slightly more detail and also includes common problems/troubleshooting](https://linuxnewbieguide.org/how-to-install-linux-on-a-macintosh-computer/)

## Linux
Well you probably already know what you are doing, but here are two helpful articles:

[Quick overview on the proccess](https://www.garron.me/en/linux/dual-boot-two-linux-distributions-distros.html)

[An example of how to install Ubuntu and Mint together](https://thelinuxuser.com/dual-boot-two-linux-distributions/)
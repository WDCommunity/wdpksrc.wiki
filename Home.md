Welcome to the WD community wiki.

In the near future, you'll find a lot of info here about WD MyCloud NAS devices.
Only OS3 based products are handled here. Most of the information used to be available on developer.mycloud.com.

The goal is to create an open source environment to build apps for the whole OS3 range in similar fashion as they do on SynoCommunity.

## Supported Devices
### ARM OS3 v2.11.xxx with kernel 3.2.40
* WD MyCloud (Gen1) 
* WD MyCloud EX2
* WD MyCloud EX4
* WD MyCloud Mirror (Gen1)

### ARM OS3 v2.30.xxx with kernel 3.10.39
* WD MyCloud (Gen2) (OS kernel)
* WD MyCloud Mirror (Gen2)
* WD MyCloud EX2100
* WD MyCloud EX4100
* WD MyCloud EX2 Ultra

### x64 OS3 v2.30.xxx with kernel 3.10.38
* WD MyCloud DL2100
* WD MyCloud DL4100

### x64 OS3 v2.30.xxx with kernel 4.1.13
* WD MyCloud PR2100
* WD MyCloud PR4100

For the new MyCloud Home series, go to MISSINGLINK. 
* WD MyCloud Home
* WD MyCloud Home Duo

## Motherload of info by Allester Fox
* https://drive.google.com/drive/folders/0B_6OlQ_H0PxVRXF4aFpYS2dzMEE

## Platform info
* https://docs.google.com/spreadsheets/d/1kdgN_Dn58hR8psrTnMHZNmpzxY6BfKERAzWCF6J5XcA/edit#gid=0

## Apps
* Crontab
  * https://community.wd.com/t/guide-how-to-make-persistent-system-changes-crontab-etc/201268
* Entware
  * https://community.wd.com/t/package-entware-the-ultimate-repo-with-about-2000-packages/213711
* Docker
  * https://community.wd.com/t/package-docker-v17-12-1-ce-for-pr2100-pr4100/222305
  * Docker for EX models coming soon.
* Emby
  * https://emby.media/community/index.php?/topic/59597-emby-server-for-western-digital-nas/
* Firmware 4.x apps
  * http://teanazar.com/wdmycloud/
* mksapkg python version
* How to create apps

## Custom firmware
* ARM models:
  * https://community.wd.com/t/clean-os-debian-openmediavault-and-other-firmwares/93714
  * https://forum.doozan.com/read.php?2,32146,32146#msg-32146
  * https://watchmysys.com/blog/2018/02/debian-on-wd-ex2100-installation-instructions/
  * Custom kernel
    * https://github.com/Johns-Q/wdmc-gen2
  * Hardware control
    * https://github.com/c-MM/mcm-daemon
    * https://github.com/halmartin/mcm-daemon
* x64 models (DL2100, DL4100, PR2100, PR4100)
  * FreeNAS
    * Easy to setup and nice web GUI. Requires 8GB+ ram though.
    * https://community.wd.com/t/firmware-freenas-on-pr2100-pr4100-updated/218730
  * Ubuntu
    * Recommended as it's easy to setup and maintain, but no web GUI out of the box.
    * https://community.wd.com/t/guide-how-to-install-ubuntu-18-04-server-on-the-my-cloud-pr4100-nas/232786
  * Debian
    * Great guide, but requires a bit of fiddling with the kernel.. supports OpenMediaVault though.
    * https://community.wd.com/t/guide-how-to-install-debian-linux-on-the-my-cloud-pr4100-nas/217141
  * Custom kernel
    * https://github.com/michaelroland/wdnas-dl2100-kernel
  * Hardware control (fan, temperature, lcd, ...)
    * https://github.com/michaelroland/wdnas-dl2100-hwtools
  
## Contribute

All help is welcome.
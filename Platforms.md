**WARNING: THIS WIKI IS ONLY INTENDED TO BE USED WITH AMPART PRIOR TO COMMIT 2706de76d36d0663eb2d352cc197a3d236c7a490 (v0.1.1), FOR DOCUMENTATION OF THE CURRENT VERSION, READ THE DOC IN THE REPO DIRECTLY**

## EmuELEC
EmuELEC is the only platform that I official support, ampart is included in EmuELEC officially and releases since 4.6-test includes it directly. You can use ampart direct from post-4.6-test images, and use the bundled installation script aminstall.

The partprobe feature works since EmuELEC's Amlogic kernel comes with Amlogic's emmc driver which supports Amlogic's proprietary emmc partition format

If you want to use ampart on other versions of EmuELEC, you need to download ampart from ampart's release page, or build it from source with the corresponding toolchain

## CoreELEC
CoreELEC is only partially supported (you can run it but issues won't get responses here) since ampart is not included in CoreELEC's source.

The partprobe feature works since EmuELEC's Amlogic kernel comes with Amlogic's emmc driver which supports Amlogic's proprietary emmc partition formatThe 

If you want to use ampart on CoreELEC, you'll have to download ampart from release page, or build it from source with the corresponding toolchain

## Armbian
Armbian is only partially supported (you can run it but issues won't get responses here) since ampart is not included in Armbian's source

The partprobe feature won't work on Armbian with mainline Linux kernel, and you have to use blkdevparts kernel command line or loop mount to utilize the created partitions

If you want to use ampart on Armbian, you'll have to build ampart from source. You can do this on Armbian itself since Armbian is a full-featured Linux distro which has all neccessary build tools (make, gcc, zlib)

## OpenWrt
OpenWrt is only partially supported (you can run it but issues won't get responses here) since ampart is not included in OpenWrt's source

The partprobe feature won't work on OpenWrt with mainline Linux kernel, and you have to use blkdevparts kernel command line or loop mount to utilize the created partitions

If you want to use ampart on OpenWrt, you'll have to build ampart from source. You can do this on OpenWrt itself since you can download all neccessary build tools (make, musl, zlib) via OpenWrt's powerful opkg

## ArchLinux
ArchLinux is the platform ampart is developed on tested on. Dynamic and static releases of what I use to test are available on release page.

ampart is built to support both actual eMMC drive and dumped images, you can always try ampart with your emmc/reserved partition dump to verify if it works with your eMMC

You can also build ampart from source
## Other Linux platforms
You can try the static releases, but you're suggested to build from source
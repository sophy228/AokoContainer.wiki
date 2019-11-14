Welcome to the AokoContainer wiki!

You had better use this tool with the [Celadon](https://github.com/projectceladon/ )  (Open source Android software reference stack on Intel architecture) to run a Linux inner Android

You can also use this with [libhybris](https://github.com/sophy228/libhybris) implement Linux with its GUI in Android.


AokoContainer is a tool witch help you use the legacy Linux environment on Celadon.

read Celadon with  Linux Runtime-Implementation.pptx for more design infromation

Prepare the Linux RootFS image:

•Download the the Rootfs of the Linux with Debootstrap


Please follow this  Debootstrap Wiki to download the rootfs of Linux (Ubuntu) you needed:

main # mkdir /ubuntu_xenial_1604
main # debootstrap --arch=amd64 xenial /ubuntu_xenial_1604 http://archive.ubuntu.com/ubuntu

Change the "xenial" to "bionic" if you want to use 18.04.




•Create a EXT4 image file





main # truncate --size=2G rootfs.img
main # mkfs.ext4 rootfs.img

•Mount the image file and copy all the rootfs files to the image


main # mkdir /mnt
main # sudo mount -o loop rootfs.img /mnt
main # sudo rsync --verbose --archive --one-file-system  --xattrs --hard-links --numeric-ids --sparse --acls /ubuntu_xenial_1604/ /mnt/
main # sudo umount /mnt

Build the Celadon With Linux Runtime tools 

•Build the libfuse under the Celadon source tree:

Download the libfuse project from  android libfuse into the Celadon source tree and build it with "mm"


•Build the CLRD/CLRC under the Celadon source tree:

Download the clrd project from Celadon with Linux Project into the Celadon source tree and build it with "mm"

The binary built out is :
out/target/product/gordon_peak/system/bin/clrc
out/target/product/gordon_peak/system/bin/clrd


Push all the files into the device

main # adb push rootfs.img /data/vendor/rootfs.img
main # adb push clrd /data/
main # adb push clrc /data/

Usage of CLRD/CLRC

clrd is daemon service witch create the Linux runtime environment with Linux rootfs image.

•clrd can only run with selinux disabled or in passive mode, otherwise:



gordon_peak:/data # ./clrd
disable selinux or setenforce 0 and retry

•clrd usage:

clrd [-b][-p] -l <rootfs.image> -t <mount point>

-b :  clrd will work as bash mode rather than a daemon service. By default clrd will work as 'systemd' mode

-p:   clrd will create a new pid namespace for Linux environment.

-l <rootfs.image>: specify the rootfs image.

-t <mount point> : specify the folder where the rootfs will be mounted. 


•clrc usage:

clrc <program>

it will enter the Linux envrionment created by clrd and run the program of the linux.





•Typical scenario:

Want to Use the Linux tool with clrd directly:


gordon_peak:/data # ./clrd -b -p -l /data/vendor/rootfs.img -t /data/vendor/

Want to Use the Linux tool with clrd directly but need see all the processes of Android:


gordon_peak:/data # ./clrd -b -l /data/vendor/rootfs.img -t /data/vendor/

Want to Use the clrd as service and launch the whole Linux with 'systemd'


gordon_peak:/data # ./clrd -p -l /data/vendor/rootfs.img -t /data/vendor/

gordon_peak:/data # ./clrc bash

notice that: you must use '-p' when you want to work as 'systemd' mode to launch the whole Linux






Some other tips:

•Network:

Linux runtime can only get DNS if current net link of Android can "connect to Internet", however, by default Android will use "google website" to do the check. So connect the wifi which can access the google or 

adb shell settings put global captive_portal_mode 0

to disable the check.


•Username:
Run /clrdfs/usergroup.sh to add the Android user name into Linux.



•Celadon P:

Due to the PARANOID NETWORK feature of Android in previous kernel, you must change the user '_apt‘ 's gid to 3003 to let apt-get work.








Build the Celadon With Linux Runtime tools on Plain Linux

Download the clrd project from Celadon with Linux Project  and build it with cmake

main # cd celadon-with-linux-runtime
main # mkdir build
main # cmake ..
main # make


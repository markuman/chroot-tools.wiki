# createchroot (experimental)

This will setup the chroot folder install on your system.  
This work without root privileges only on Debian-based systems. 



    :~# ./createchroot arch folder/to/install/chroot/
    This will install arch linux chroot from scratch 

    :~$ cat /etc/os-release 
    PRETTY_NAME="Debian GNU/Linux 7 (wheezy)"
    NAME="Debian GNU/Linux"
    VERSION_ID="7"
    VERSION="7 (wheezy)"
    ID=debian
    ANSI_COLOR="1;31"
    HOME_URL="http://www.debian.org/"
    SUPPORT_URL="http://www.debian.org/support/"
    BUG_REPORT_URL="http://bugs.debian.org/"
    :~$ ./createchroot folder/chroot/
    This will install a Debian Wheezy chroot without beeing root _(fakechroot is needed!)_


# notes

trusty
    
    debootstrap --variant=minbase trusty trusty http://archive.ubuntu.com/ubuntu

sid 

    debootstrap sid sid/ http://cdn.debian.net/debian/
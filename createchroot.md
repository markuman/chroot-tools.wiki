# createchroot (experimental)

This will setup the chroot folder install on your system.  
This work without root privileges only on Debian-based systems. 

    :~$ ./createchroot proot
    This will git clone the proot source, try to build it to ~/.bin/proot/ and add this path to your ~/.bashrc path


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
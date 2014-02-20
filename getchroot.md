# getchroot
They are downloaded automaticaly to `~/.getchroot/` and will be extracted to the given folder.  
Furthermore, `getchroot proot` will download a precompiled proot binary to `~/.bin/proot/` and add it to your ~/.bashrc path.

        ./getchroot --help
        ./getchroot <distribution> <folder>

        <distribution>: arch wheezy sid percise raring fedora
                This will download a prepared tar.xz file to ~/.getchroot/ and extract to your given folder


        EXAMPLES

        :~$ ./getchroot arch mychrootarch
        This will download arch.tar.xz to ~/.getchroot/ if not available and extract it to mychrootarch/

	:~$ ./getchroot proot
        This will download a precompiled proot binary for x86_64 to ~/.bin/proot/ and add this path to your ~/.bashrc

The fact that the containers are tared as root user, you might be get some extract error for `dev/` devices. This should have no impact!

#### About container files (*.tar.xz)


* For Arch Linux: simply `pacstrap -dGM <folder>` is used
  * First you have to setup pacman. `pacman-key --init && pacman-key --populate archlinux` and setup the Mirrorlist!
* For Debian/Ubuntu: simply `debootstrap <release> <folder> <mirror>` is used
* For Fedora

		mkdir -p /chroot/devel/var/lib/rpm
		rpm --root /chroot/devel --initdb
		yumdownloader --destdir=/tmp fedora-release
		rpm --root /chroot/devel -ivh /tmp/fedora-release*rpm
		yum --installroot=/chroot/devel install bash yum
		yum --installroot=/chroot/devel groupinstall "minimal install"



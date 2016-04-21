# getchroot
They are downloaded automaticaly to `~/.getchroot/` and will be extracted to the given folder.  


        ./getchroot --help
        ./getchroot <distribution> <folder>

        <distribution>: arch wheezy sid percise raring fedora


        EXAMPLES

        :~$ ./getchroot arch mychrootarch
        This will download arch.tar.xz to ~/.getchroot/ if not available and extract it to mychrootarch/

The fact that the containers are tared as root user, you might be get some extract error for `dev/` devices. This should have no impact!

#### About container files (*.tar.xz)


* For Arch Linux: simply `pacstrap -dGM <folder>` is used
  * First you have to setup pacman. `pacman-key --init && pacman-key --populate archlinux` and setup the Mirrorlist!
* For Debian/Ubuntu: simply `debootstrap <release> <folder> <mirror>` is used
* For Fedora

### old with yum

		mkdir -p /chroot/devel/var/lib/rpm
		rpm --root /chroot/devel --initdb
		yumdownloader --destdir=/tmp fedora-release
		rpm --root /chroot/devel -ivh /tmp/fedora-release*rpm
		yum --installroot=/chroot/devel install bash yum
		yum --installroot=/chroot/devel groupinstall "minimal install"

### new with dnf

		mkdir -p /chroot/devel/var/lib/rpm
		rpm --root /chroot/devel --initdb
		dnf download --destdir=/tmp fedora-release
		???

# centos



		mkdir -p /chroot/devel/var/lib/rpm
		rpm --root /chroot/devel --initdb
		yum install yum-utils
		yumdownloader --destdir=/tmp centos-release
		# centos 5 needs --nodeps option
		rpm --root /chroot/devel -ivh /tmp/centos-release*rpm 
		yum --installroot=/chroot/devel install bash yum
		# centos 5 doesn't know "minimal install", using "Base" instead"
		yum --installroot=/chroot/devel groupinstall "minimal install"


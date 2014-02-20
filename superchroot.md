# superchroot

`systemd-nspawn`, `arch-chroot` and `chroot` needs root previleges (automatically selected if user is root).  
`fakechroot` is the first choice if you use it as unprevilege user. Due different glibc versions this might be only work if you try to chroot the same system 
as your host system.


        superchroot <folder>
        superchroot [chroot-option] <folder>

        [chroot options]: systemd (root), chroot (root), fakechroot, proot, exit (umount directories from chroot methode)


        EXAMPLES - force method
        ~$: su -c "superchroot systemd arch/"
        ~$: sudo superchroot chroot arch/
        ~$: superchroot proot arch/
        ~$: superchroot fakechroot arch/

        EXAMPLES - automaticaly best choice
        ~#: superchroot arch/
        ~$: superchroot arch/



### As user – fakechroot

        host	image>>         Raring          Precise         Wheezy          Fedora         Arch
     
        Saucy         		  yes               no              no              yes            no
        Precise        		  no                yes             no              no             no
        Wheezy        		  no                no              yes             no             no
        Fedora        		  no                no              no              yes            no
        Arch          		  no                no              no              no             yes

There are glibc conflicts if host system != chroot system. So for example on Fedora Host, setting up a Fedora chroot.

    ~$: getchroot fedora ~/testchroot && superchroot ~/testchroot 

You can create a user like `useradd -m -g users -s /bin/bash maxpower` and login with `su maxpower`. If you do `su - maxpower` you'll be
kicked out of the chroot and the boundaries between chroot and host system are blurred!!

The process of the fakechroot is called `/usr/bin/faked-sysv`. So you can renice it etc. pp.



### As user – proot (experimental)

This should work with every host system when proot is installed. But you have only read/run access and are not able to modify the chroot.
Some work is needed to create a edit-able workdirectory for prooted chroot environments.
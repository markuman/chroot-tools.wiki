You can create instantly a copy of your host system to chroot it – without touching your host system!  
This is done by the help of the fuse driver `facadefs`.

    ~$: createchroot host ~/my-host-clone/

This creates two directories. `~/my-host-clone/root`, which is simply a copy of your root directory. And `~/my-host-clone/cache`. This is where facadefs will store all changes which you are performing in your chroot/root folder.  


    ~$: superchroot ~/my-host-clone/root/

This will use `fakechroot`. You can do nearly everything in this chroot as you can do as a user in your real system. That means, you can't install packages, although the chroot tells you, that you're user 'root' _(this is because fakechroot gives you fakeroot permissions)_.


    ~$: sudo superchroot chroot ~/my-host-clone/root/
    ~$: su -c "superchroot chroot ~/my-host-clone/root/"
    ~#: superchroot chroot ~/my-host-clone/root/

This will force the classic `chroot` methode of superchroot. You have to do this on every systemd powered Linux, because the systemd methode will fail in combination with facadefs!  
If you're doing superchroot as root-user, you probable can do everything  - removing/installing packages etc. Remember, all changes are written to `~/my-host-clone/cache/`.
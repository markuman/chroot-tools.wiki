
## Share running X-Server
You can start GUI applications from you Linux chroot.

1. set on your linux host system  

        :~$ xhost +
        access control disabled, clients can connect from any host

2. in your chroot linux (this will use the same X server as your host linux is using) 
 
        :~# export DISPLAY=:0.0

Just start your application in the chroot e.g. `octave --force-gui` or `luakit`

    
## Own X-Server environment for your chroot

1. Install xnest on your Host Linux. For Arch Linux e.g. `pacman -S xorg-server-xnest`
2. Start a blank xnest

         :~$ Xnest -ac :1

3. In you chroot Linux

         :~# export DISPLAY=localhost:1

4. Start a desktop environment in your chroot

         :~$ start lxde


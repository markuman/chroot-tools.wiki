You can start GUI applications from you Linux chroot.

1. set on your linux host system  

        :~$ xhost +
        access control disabled, clients can connect from any host

2. in your chroot linux (this will use the same X server as your host linux is using) 
 
        :~# export DISPLAY=:0.0

Just start your application in the chroot e.g. `octave --force-gui` or `luakit`

    

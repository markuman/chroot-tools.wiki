## Install proot to your home directory

It will be installed to `~/.bin/proot/` folder. No root-access is needed.

### using prebuild binary

        printf "wget prebuild x86_64 proot binary\n"
        mkdir -p ~/.bin/proot/
        wget -O ~/.bin/proot/proot http://static.proot.me/proot-x86_64
        chmod u+x ~/.bin/proot/proot
        echo "PATH=\$PATH:~/.bin/proot/" >> ~/.bashrc
        echo "export PATH" >> ~/.bashrc
        . ~/.bashrc # update bashrc

### build yourself

        mkdir -p ~/.bin/proot/ && cd ~/.bin/proot/
        git clone https://github.com/cedric-vincent/PRoot.git /tmp/proot/
        make -f /tmp/proot/src/GNUmakefile
        echo "PATH=$PATH:~/.bin/proot/" >> ~/.bashrc
        echo "export PATH" >> ~/.bashrc
        . ~/.bashrc
        rm -rf /tmp/proot/

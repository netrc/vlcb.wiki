At VPS:

    $ mkdir .ssh
    $ chmod 700 .ssh
    $ ssh -T git@github.com
    # entered passphrase
    # copied *.pub to github.com
    $ git config --global user.name "r c"
    $ git config --global user.email my@email
    $ cd src
    $ git clone https://netrc@github.com/netrc/vlcb.git


Installs

See https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager

    # wget http://nodejs.tchol.org/repocfg/el/nodejs-stable-release.noarch.rpm
    # yum localinstall --nogpgcheck nodejs-stable-release.noarch.rpm
    # yum install nodejs-compat-symlinks npm

Node

    # npm install -g express   // into /usr/lib/node_modules/express

iptables for port 80 access...
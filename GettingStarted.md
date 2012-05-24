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
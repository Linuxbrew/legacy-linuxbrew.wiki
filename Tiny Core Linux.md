Installing Linuxbrew on Tiny Core Linux
================================================================================

These instructions install [Linuxbrew][] on a [boot2docker][] [container][Docker] in a [VirtualBox][] image, which runs [Tiny Core Linux][].

```sh
brew install boot2docker caskroom/cask/brew-cask
brew cask install virtualbox
boot2docker init
boot2docker up
boot2docker ssh
tce-load -iw bash compiletc curl ncurses-utils ruby-2.1
sudo ln -sf /usr/local/bin/bash /bin/sh
sudo ln -s /usr/local/bin/curl /usr/bin/curl
sudo ln -s /usr/local/bin/tput /usr/bin/tput
```

Now install [Linuxbrew][installation].

```sh
PATH=~/.linuxbrew/bin:/usr/local/bin:/usr/bin:/bin
TERM=xterm-color
ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/linuxbrew/go/install)"
brew doctor
ln -s /usr/local/bin/gcc ~/.linuxbrew/bin/gcc-4.7
ln -s /usr/local/bin/g++ ~/.linuxbrew/bin/g++-4.7
brew install hello && brew test -v hello; brew remove hello
```

[boot2docker]: http://boot2docker.io/
[Docker]: https://www.docker.com/
[installation]: http://brew.sh/linuxbrew/#installation
[Linuxbrew]: http://brew.sh/linuxbrew/
[Tiny Core Linux]: http://tinycorelinux.net/
[VirtualBox]: https://www.virtualbox.org/

Install Linuxbrew on Docker
================================================================================

These instructions install [Linuxbrew][] on [CoreOS][] using [Docker][], [Vagrant][] and [VirtualBox][].

```sh
brew install caskroom/cask/brew-cask
brew cask install vagrant virtualbox
git clone https://github.com/coreos/coreos-vagrant/
cd coreos-vagrant
vagrant up
vagrant ssh
```

Install dependencies
================================================================================

```sh
docker pull phusion/baseimage
docker run phusion/baseimage sudo apt-get update
docker run phusion/baseimage sudo apt-get install gcc ruby
docker run -it phusion/baseimage /bin/sh
```

Install [Linuxbrew][installation]
================================================================================

```sh
PATH=~/.linuxbrew/bin:/usr/bin:/bin
ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/linuxbrew/go/install)"
brew doctor
ln -s /usr/bin/gcc ~/.linuxbrew/bin/gcc-4.9
ln -s /usr/bin/g++ ~/.linuxbrew/bin/g++-4.9
brew install hello && brew test -v hello; brew remove hello
```

[CoreOS]: https://coreos.com/
[Docker]: https://www.docker.com/
[installation]: http://brew.sh/linuxbrew/#installation
[Linuxbrew]: http://brew.sh/linuxbrew/
[Vagrant]: http://www.vagrantup.com/
[VirtualBox]: https://www.virtualbox.org/

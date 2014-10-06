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
docker run -it ubuntu sh -c 'apt-get update && apt-get install -y curl gcc make ruby && /bin/bash'
```

Install [Linuxbrew][installation]
================================================================================

```sh
useradd -m linuxbrew
sudo -u linuxbrew -i /bin/bash
PATH=~/.linuxbrew/bin:/usr/sbin:/usr/bin:/sbin:/bin
yes |ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/linuxbrew/go/install)"
brew install hello && brew test -v hello; brew remove hello
```

[CoreOS]: https://coreos.com/
[Docker]: https://www.docker.com/
[installation]: http://brew.sh/linuxbrew/#installation
[Linuxbrew]: http://brew.sh/linuxbrew/
[Vagrant]: http://www.vagrantup.com/
[VirtualBox]: https://www.virtualbox.org/

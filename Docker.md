Install [Linuxbrew][] on [Docker][]
================================================================================

Run the [Ubuntu][] [Docker][] container in a [VirtualBox][] using [Vagrant][]
================================================================================

```sh
brew install caskroom/cask/brew-cask
brew cask install vagrant virtualbox
git clone https://github.com/coreos/coreos-vagrant/
cd coreos-vagrant
vagrant up
vagrant ssh
docker run -it ubuntu /bin/bash
```

Install [Linuxbrew][installation]
================================================================================

```sh
apt-get update
apt-get install -y curl g++ make ruby
useradd -m linuxbrew
sudo -u linuxbrew -i /bin/bash
PATH=~/.linuxbrew/bin:/usr/sbin:/usr/bin:/sbin:/bin
yes |ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/linuxbrew/go/install)"
brew install hello && brew test -v hello; brew remove hello
```

[Docker]: https://www.docker.com/
[installation]: http://brew.sh/linuxbrew/#installation
[Linuxbrew]: http://brew.sh/linuxbrew/
[Ubuntu]: http://www.ubuntu.com/
[Vagrant]: http://www.vagrantup.com/
[VirtualBox]: https://www.virtualbox.org/

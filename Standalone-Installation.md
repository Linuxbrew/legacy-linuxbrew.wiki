Standalone Installation of Linuxbrew
================================================================================

Install Linuxbrew with a new GCC compiler, binutils and glibc tool chain so that it does not use the compiler or libraries of the host system.

Docker
================================================================================

Standalone Linuxbrew has a Docker image, [sjackman/linuxbrew-standalone][].

```sh
docker pull sjackman/linuxbrew-standalone
docker run sjackman/linuxbrew-standalone sh -c 'brew install hello && hello'
```

Also see the [Dockerfile][] at [sjackman/docker-linuxbrew][].

[sjackman/linuxbrew-standalone]: https://registry.hub.docker.com/u/sjackman/linuxbrew-standalone/
[Dockerfile]: https://github.com/sjackman/docker-linuxbrew/tree/master/linuxbrew-standalone/Dockerfile
[sjackman/docker-linuxbrew]: https://github.com/sjackman/docker-linuxbrew

Dependencies
================================================================================

+ **Ruby** 1.8.6 or newer
+ **GCC** 4.2 or newer
+ **Linux** 2.6.16 or newer
+ **64-bit x86** or **32-bit ARM** platform

Paste at a Terminal prompt:

### Debian or Ubuntu

```sh
sudo apt-get install -y curl g++ gawk m4 make patch ruby tcl
```

### Fedora, CentOS or Red Hat

```sh
sudo yum groupinstall 'Development Tools' && sudo yum install curl irb m4 ruby
```

RHEL5/Centos5: Notice that Ruby 1.8.5 is too old. You will have [to build a new Ruby](https://www.ruby-lang.org/en/documentation/installation/#building-from-source), which fortunately is straightforward.

Install Linuxbrew (tl;dr)
================================================================================

Paste the following at a Terminal prompt:

```sh
PATH=~/.linuxbrew/bin:/usr/local/bin:/usr/bin:/bin
unset LD_LIBRARY_PATH PKG_CONFIG_PATH
yes | ruby -e "$(curl -fsSL https://raw.github.com/Linuxbrew/linuxbrew/go/install)"

brew doctor

mkdir ~/.linuxbrew/lib
ln -s ~/.linuxbrew/lib ~/.linuxbrew/lib64
ln -s /usr/lib64/libstdc++.so.6 /lib64/libgcc_s.so.1 ~/.linuxbrew/lib/

# before this, you may want to `brew edit glibc` to produce compatibility for your particular kernel, for example:
# "--enable-version=2.6.18"

brew install glibc
brew unlink glibc
brew install https://raw.githubusercontent.com/Homebrew/homebrew-dupes/master/zlib.rb
brew reinstall binutils
brew link glibc
brew install patchelf
brew install gcc --with-glibc -v
rm -f ~/.linuxbrew/lib/{libstdc++.so.6,libgcc_s.so.1}
brew link gcc

brew install bzip2 curl expat git
brew tap homebrew/dupes
brew install coreutils findutils gawk gnu-sed gnu-which grep libpng libxml2 libxslt make ncurses readline
ln -s ncursesw/curses.h ncursesw/form.h ncursesw/ncurses.h ncursesw/term.h ncursesw/termcap.h ~/.linuxbrew/include/
ln -s libncurses.a ~/.linuxbrew/lib/libcurses.a
ln -s libncurses.so ~/.linuxbrew/lib/libcurses.so
brew install ruby
PATH=$HOME/.linuxbrew/bin:$HOME/.linuxbrew/sbin
brew install hello && brew test hello; brew remove hello
```

If something goes wrong, see below for detailed instructions that will help with troubleshooting.

Sanitize the environment
================================================================================

```sh
PATH=/usr/bin:/bin
unset LD_LIBRARY_PATH PKG_CONFIG_PATH
```

Set other environment variables
================================================================================

Building the GCC toolchain requires a large amount of temporary disk space. If your default temporary volume is small, set the `HOMEBREW_TEMP` environment variable.

```sh
export HOMEBREW_TEMP=/var/tmp
```

Install Linuxbrew
================================================================================

Set the `PATH` environment variable.

```sh
PATH="~/.linuxbrew/bin:~/.linuxbrew/sbin:$PATH"
```

Download Linuxbrew.

```sh
ruby -e "$(curl -fsSL https://raw.github.com/Linuxbrew/linuxbrew/go/install)"
```

Or use git if you prefer.

```sh
git clone https://github.com/Linuxbrew/linuxbrew.git ~/.linuxbrew
```

Create symlinks for gcc
================================================================================

Skip this section on Ubuntu, Debian, or if your preferred compiler already has GCC executables named `gcc-X.X` found in your path, such as `gcc-4.8`.

```sh
ln -s $(which gcc) `brew --prefix`/bin/gcc-$(gcc -dumpversion |cut -d. -f1,2)
ln -s $(which g++) `brew --prefix`/bin/g++-$(g++ -dumpversion |cut -d. -f1,2)
ln -s $(which gfortran) `brew --prefix`/bin/gfortran-$(gfortran -dumpversion |cut -d. -f1,2)
brew install hello && brew test hello; brew remove hello
```

To use GCC 4.4 on CentOS 5
--------------------------------------------------

```sh
sudo yum install gcc44 gcc44-c++
ln -s /usr/bin/gcc44 `brew --prefix`/bin/gcc-4.4
ln -s /usr/bin/g++44 `brew --prefix`/bin/g++-4.4
ln -s /usr/bin/gfortran44 `brew --prefix`/bin/gfortran-4.4
brew install --cc=gcc-4.4 hello && brew test hello; brew remove hello
```

Install the compiler tool chain
================================================================================

Install glibc
--------------------------------------------------

```sh
brew install glibc
brew remove binutils
brew unlink glibc
brew test glibc
brew install hello && brew test hello; brew remove hello
ln -s lib `brew --prefix`/lib64
```

Install zlib
--------------------------------------------------

```sh
brew install https://raw.githubusercontent.com/Homebrew/homebrew-dupes/master/zlib.rb
```

Install binutils
--------------------------------------------------

```sh
brew install binutils
brew install hello && brew test hello; brew remove hello
```

Install gcc
--------------------------------------------------

```sh
brew link glibc
brew install patchelf
ln -s /usr/lib64/libstdc++.so.6 /lib64/libgcc_s.so.1 `brew --prefix`/lib/
brew install gcc --with-glibc -v
rm -f `brew --prefix`/lib/{libstdc++.so.6,libgcc_s.so.1}
brew link gcc
brew install hello && brew test hello; brew remove hello
```

Install core libraries and utilities
================================================================================

```sh
brew install bzip2 curl expat git
brew tap homebrew/dupes
brew install coreutils findutils gawk gnu-sed gnu-which grep libpng libxml2 libxslt make ncurses readline ruby
PATH=`brew --prefix`/bin:`brew --prefix`/sbin
brew install hello && brew test hello; brew remove hello
```

Create symlinks
================================================================================

```sh
ln -s ncursesw/curses.h ncursesw/form.h ncursesw/ncurses.h ncursesw/term.h ncursesw/termcap.h `brew --prefix`/include
ln -s libncurses.a `brew --prefix`/lib/libcurses.a
ln -s libncurses.so `brew --prefix`/lib/libcurses.so
```


Ubuntu 14.04 specific tl;dr setup script
================================================================================

Download the linked [linuxbrew-standalone.sh](https://gist.github.com/ahundt/1478c6771d1247b546c4) and run:

    sh linuxbrew-standalone.sh

It is tested and working in 14.04 with a couple of small caveats listed below in the TODO comments.

```bash
# /bin/bash
set -e
set -u
set -x

cd $HOME

# TODO: The next ln -s line breaks cross compiling with multiarch, need an alternative!
#       source: http://stackoverflow.com/a/9004026/99379
if [! -d "/usr/lib64" ]; then
  # Control will enter here if $DIRECTORY exists.
  sudo ln -s /usr/lib/x86_64-linux-gnu /usr/lib64 
fi
sudo apt-get update -y
sudo apt-get update --fix-missing -y
sudo apt-get install build-essential curl g++ git m4 ruby texinfo libbz2-dev libcurl4-openssl-dev libexpat-dev libncurses-dev zlib1g-dev gawk make patch tcl -y

unset LD_LIBRARY_PATH PKG_CONFIG_PATH HOMEBREW_CC
PATH=$HOME/.linuxbrew/bin:/usr/local/bin:/usr/bin:/bin

if [! -d "$HOME/.linuxbrew" ]; then
  yes | ruby -e "$(curl -fsSL https://raw.github.com/Linuxbrew/linuxbrew/go/install)"
  # hang on here. you will have to press return
  # note that even if brew doctor is a little unhappy we want to keep going
  brew doctor || true

  mkdir $HOME/.linuxbrew/lib
  ln -s lib $HOME/.linuxbrew/lib64
  ln -s $HOME/.linuxbrew/lib $HOME/.linuxbrew/lib64
  ln -s /usr/lib64/libstdc++.so.6 /lib64/libgcc_s.so.1 $HOME/.linuxbrew/lib/
fi
PATH=$HOME/.linuxbrew/lib:$PATH
export PATH
LIBRARY_PATH=$HOME/.linuxbrew/lib
export LIBRARY_PATH
LD_LIBRARY_PATH=$HOME/.linuxbrew/lib
export LD_LIBRARY_PATH

# before this, you may want to `brew edit glibc` to produce compatibility for your particular kernel, for example:
# "--enable-version=2.6.18"

#brew unlink gawk
brew install glibc
brew unlink glibc
brew install https://raw.githubusercontent.com/Homebrew/homebrew-dupes/master/zlib.rb
brew install binutils
brew link glibc
brew install patchelf
brew install gcc --with-glibc --only-dependencies -v
# When tested gcc was working except for the linking step, that's why it is force-accepted with ||true
# TODO: make it so force accepting isn't necessary and errors are shown correctly
brew install gcc --with-glibc -v || true
rm -f $HOME/.linuxbrew/lib/{libstdc++.so.6,libgcc_s.so.1}
#brew link gcc --overwrite
brew unlink gcc && brew link gcc
export HOMEBREW_CC=gcc

brew install bzip2 curl expat
brew install git --with-brewed-curl --with-brewed-openssl --without-tcl-tk
brew tap homebrew/dupes
brew install coreutils findutils gawk gnu-sed gnu-which grep libpng libxml2 libxslt make ncurses readline
#ln -s ncursesw/curses.h ncursesw/form.h ncursesw/ncurses.h ncursesw/term.h ncursesw/termcap.h $HOME/.linuxbrew/include/
#ln -s libncurses.a $HOME/.linuxbrew/lib/libcurses.a
#ln -s libncurses.so $HOME/.linuxbrew/lib/libcurses.so
brew install ruby
PATH=$HOME/.linuxbrew/bin:$HOME/.linuxbrew/sbin
brew install hello && brew test hello; brew remove hello
```

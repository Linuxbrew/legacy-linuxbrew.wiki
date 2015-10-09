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

Install Linuxbrew (tl;dr)
================================================================================

Paste at a Terminal prompt:

```sh
PATH=~/.linuxbrew/bin:/usr/local/bin:/usr/bin:/bin
unset LD_LIBRARY_PATH PKG_CONFIG_PATH HOMEBREW_CC
ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/linuxbrew/go/install)"

# hang on here. you will have to press return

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
export HOMEBREW_CC=gcc-4.9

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

Dependencies
================================================================================

+ **Ruby** 1.8.6 or later
+ **GCC** 4.2 or later
+ **Linux** 2.6.16 or later

RHEL5/Centos5: Notice that Ruby 1.8.5 is too old. [You will have to build a new Ruby which fortunately is straightforward](https://www.ruby-lang.org/en/documentation/installation/#building-from-source).

Sanitize the environment
================================================================================

```sh
PATH=/usr/bin:/bin
unset LD_LIBRARY_PATH PKG_CONFIG_PATH HOMEBREW_CC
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
ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/linuxbrew/go/install)"
```

Or use git if you prefer.

```sh
git clone https://github.com/Homebrew/linuxbrew.git ~/.linuxbrew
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
export HOMEBREW_CC=gcc-4.4
brew install hello && brew test hello; brew remove hello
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
export HOMEBREW_CC=gcc-4.9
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

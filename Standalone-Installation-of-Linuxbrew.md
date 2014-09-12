Standalone Installation of Linuxbrew
================================================================================

These instructions install Linuxbrew so that it is standalone and does not use compilers and libraries from the host operating system.

Dependencies
================================================================================

* **Ruby** 1.8.6 or newer
+ **GCC** 4.2 or newer

Sanitize the environment
================================================================================

```sh
PATH=/usr/bin:/bin
unset LD_LIBRARY_PATH HOMEBREW_CC
```

Set other environment variables
================================================================================

Building the GCC toolchain requires a large amount of temporary disk space. If your default temporary volume is small, set the `HOMEBREW_TEMP` environment variable.

```sh
export HOMEBREW_TEMP=/var/tmp
```

Install Linuxbrew
================================================================================

```sh
prefix=~/.linuxbrew
PATH="$prefix/bin:$prefix/sbin:$PATH"
```

Download Linuxbrew.

```sh
ruby -e "$(wget -O- https://raw.github.com/Homebrew/linuxbrew/go/install)"
```

Or use git if you prefer.

```sh
git clone https://github.com/Homebrew/linuxbrew.git $prefix
```

Use a compiler other than gcc
================================================================================

Skip this section if you want to use the compilers `gcc` and `g++` found in your `PATH`.
If you wish to use a different compiler, adapt the following instructions to your system.

```sh
ln -s /usr/bin/gcc44 $prefix/bin/gcc-4.4
ln -s /usr/bin/g++44 $prefix/bin/g++-4.4
ln -s /usr/bin/gfortran44 $prefix/bin/gfortran-4.4
export HOMEBREW_CC=gcc-4.4
brew install hello && brew test -v hello; brew remove hello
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
brew install hello && brew test -v hello; brew remove hello
ln -s lib $prefix/lib64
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
brew install hello && brew test -v hello; brew remove hello
```

Install gcc
--------------------------------------------------

```sh
brew link glibc
ln -s /usr/lib64/libstdc++.so.6 /lib64/libgcc_s.so.1 $prefix/lib/
brew install gcc --with-glibc -v
rm -f $prefix/lib/{libstdc++.so.6,libgcc_s.so.1}
brew link gcc
export HOMEBREW_CC=gcc-4.9
brew install hello && brew test -v hello; brew remove hello
```

Install core libraries and utilities
================================================================================

```sh
brew install curl expat git
brew tap homebrew/dupes
brew install bzip2 coreutils findutils gawk gnu-sed gnu-which grep libpng libxml2 libxslt make ncurses readline
PATH=$prefix/bin:$prefix/sbin
brew install hello && brew test -v hello; brew remove hello
```

Create symlinks
================================================================================

```sh
cd $prefix/bin
ln -s gcc-4.9 gcc
ln -s g++-4.9 g++
ln -s gcc cc
ln -s g++ c++

cd $prefix/include
ln -s ncursesw/curses.h .

cd $prefix/lib
ln -s libncursesw.so libncurses.so
ln -s libncursesw.so libcurses.so
```

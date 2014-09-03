Standalone Installation of Linuxbrew using sysroot
================================================================================

These instructions install Linuxbrew so that it is standalone and does not use compilers and libraries from the host operating system.

Check for dependencies
================================================================================

```sh
which gcc g++ git ruby
```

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
PATH="$prefix/bin:$PATH"
git clone -b sysroot https://github.com/Homebrew/linuxbrew.git $prefix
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

Install binutils
--------------------------------------------------

```sh
brew install binutils --default-names
brew install hello && brew test -v hello; brew remove hello
```

Install glibc
--------------------------------------------------

```sh
brew install glibc --with-linux-headers --with-binutils
brew unlink glibc
brew remove xz
chmod +x `brew --prefix glibc`/lib/{ld-linux-x86-64.so.2,libc.so.6}
brew test glibc
brew install hello && brew test -v hello; brew remove hello
```

Install zlib
--------------------------------------------------

```sh
brew tap homebrew/dupes
brew install zlib
```

Install binutils --with-sysroot
--------------------------------------------------

```sh
brew reinstall binutils --with-sysroot --default-names
brew install hello && brew test -v hello; brew remove hello
```

Install glibc --with-sysroot
--------------------------------------------------

```sh
brew install glibc-sysroot --with-sysroot --with-linux-headers --with-binutils
brew unlink glibc-sysroot
chmod +x `brew --prefix glibc-sysroot`/lib/{ld-linux-x86-64.so.2,libc.so.6}
ln -s $prefix/opt/linux-headers/include/* $prefix/opt/glibc-sysroot/include
brew test glibc-sysroot
brew install hello && brew test -v hello; brew remove hello
```

Install gcc --with-sysroot
--------------------------------------------------

```sh
brew unlink linux-headers
brew link glibc-sysroot
ln -s /usr/lib64/{libstdc++.so.6,libgcc_s.so.1} $prefix/lib/
brew install gcc --with-sysroot --without-multilib -v
rm -f $prefix/lib/{libstdc++.so.6,libgcc_s.so.1}
ln -s $prefix/opt/gcc/lib64/{libstdc++.so.6,libgcc_s.so.1} $prefix/lib/
export HOMEBREW_CC=gcc-4.9
brew install hello && brew test -v hello; brew remove hello
```

Install core libraries
================================================================================

```sh
brew install curl expat libpng libxml2 ncurses openssl readline
```

Install core utilities
================================================================================

```eh
brew install bzip2 coreutils gawk make
brew install --default-names findutils gnu-sed gnu-which grep
PATH="$prefix/bin:$prefix/opt/coreutils/libexec/gnubin"
brew install hello && brew test -v hello; brew remove hello
```

Hacks and workarounds
================================================================================

libselinux
--------------------------------------------------

### Error
`error while loading shared libraries: libselinux.so.1: cannot open shared object file: No such file or directory`

### Workaround
`ln -s /lib64/libselinux.so.1 /lib64/libsepol.so.1 $prefix/lib`

pcre
--------------------------------------------------

### Error
Building fails during `make test`

### Workaround
`brew install pcre --without-check`

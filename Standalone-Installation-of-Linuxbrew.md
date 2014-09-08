Standalone Installation of Linuxbrew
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

Install binutils
--------------------------------------------------

```sh
brew install --default-names binutils
brew install hello && brew test -v hello; brew remove hello
```

Install gcc
--------------------------------------------------

```sh
brew install gcc --without-multilib -v
export HOMEBREW_CC=gcc-4.9
brew install hello && brew test -v hello; brew remove hello
```

Install glibc
--------------------------------------------------

```sh
brew install glibc --with-linux-headers --with-binutils
chmod +x `brew --prefix glibc`/lib/{ld-linux-x86-64.so.2,libc.so.6}
brew test glibc
brew install hello && brew test -v hello; brew remove hello
```

Install core libraries
================================================================================

```sh
brew tap homebrew/dupes
brew install zlib curl expat gettext libpng libxml2 ncurses openssl readline
```

Install core utilities
================================================================================

```sh
brew install --default-names findutils gnu-sed gnu-which grep
brew install bison bzip2 coreutils flex gawk make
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
`brew install --without-check pcre`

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

Install the compiler tool chain
================================================================================

Install binutils
--------------------------------------------------

```sh
brew install patchelf
brew install --default-names binutils
```


Install gcc
--------------------------------------------------

```sh
LD_LIBRARY_PATH=$prefix/lib brew install gcc --without-multilib
for i in cc1 cc1obj cc1objplus cc1plus collect2 f951 lto-wrapper lto1; do
	patchelf --set-rpath $prefix/lib $prefix/opt/gcc/libexec/gcc/x86_64-unknown-linux-gnu/4.9.1/$i
done
export HOMEBREW_CC=gcc-4.9
```

Install glibc
--------------------------------------------------

```
brew install glibc --with-linux-headers --with-binutils
brew unlink glibc
```

Test GCC
--------------------------------------------------

```sh
brew install hello
brew test -v hello
```

Install core libraries
================================================================================

```sh
brew tap homebrew/dupes
brew install curl expat gettext libpng libxml2 ncurses openssl readline zlib
brew link --force curl gettext libpng libxml2 ncurses openssl readline zlib
```

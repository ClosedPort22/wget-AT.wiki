# Building Wget-AT

## Linux

See <https://wiki.archiveteam.org/index.php/Wget_with_Lua_hooks#Installation>

## FreeBSD

Tested on FreeBSD 13.3 x86-64

```sh
# cert verification will fail without ca_root_nss
pkg install autoconf-archive automake c-ares ca_root_nss e2fsprogs-libuuid gettext-runtime gettext-tools git gperf libidn2 libunistring lua51 luajit-devel openssl pkgconf texinfo wget zstd
git clone https://github.com/ClosedPort22/wget-AT.git
cd wget-AT
# this will pull the entire gnulib repo from the internet, so be patient
./bootstrap
# enable libuuid for better UUID generation
./configure --prefix=/usr/local --with-ssl=openssl --with-cares --disable-nls --with-libuuid
pkg install gmake
gmake CPATH=/usr/local/include/lua51/
gmake install
```

# How to Build and Install

## Fedora Packages
```sh
dnf install glib2-devel fuse-devel libcurl-devel autoconf libtool
```

## Build
```sh
libtoolize
aclocal
autoconf
autoheader
automake --add-missing
```
When compiling python-sopnet on Scientific Linux (or CentOS) 6.x, three dependencies cause problems because the versions available via `yum` are not new enough:

- gcc >= 4.6.x
- python >= 2.7
- boost >= 1.42

This page gives options for satisfying each of these dependencies, then a list of additional dependencies available through `yum` at the end.

## gcc

Python-sopnet will not compile with gcc 4.4.7 provided by the repositories. The easiest way to obtain a recent version of gcc is through the [CERN's Developer Toolset repositories](http://linux.web.cern.ch/linux/devtoolset/). While Developer Toolset 2.1 provides a sufficiently new gcc and git version, [Developer Toolset 3.0](http://linux.web.cern.ch/linux/scl/) also provides python 2.7, saving the work of compiling it oneself.

To install Developer Toolset 3.0:

```bash
wget http://linuxsoft.cern.ch/cern/scl/slc6-scl.repo -O /etc/yum.repos.d/slc6-scl.repo
yum install devtoolset-3
scl enable devtoolset-3 bash
```

`gcc -v` should now show version 4.9.1. Since python 2.7 has also been installed, next install boost from the directions below.

## python

If you chose to install Developer Toolset 2.1 instead of 3.0, or installed gcc through another means, you must compile python 2.7 yourself. Following [this guide](http://toomuchdata.com/2014/02/16/how-to-install-python-on-centos/):

```bash
yum install zlib-devel bzip2-devel openssl-devel ncurses-devel sqlite-devel readline-devel tk-devel gdbm-devel db4-devel libpcap-devel xz-devel

wget http://python.org/ftp/python/2.7.6/Python-2.7.6.tar.xz
tar xf Python-2.7.6.tar.xz
cd Python-2.7.6
./configure --prefix=/usr/local --enable-unicode=ucs4 --enable-shared LDFLAGS="-Wl,-rpath /usr/local/lib"
make && make altinstall
```

## boost

Both `yum` and the Developer Toolsets provide an outdated version of boost, 1.41. Python-sopnet requires at least 1.42. Travis-CI runs 1.48, and most of the active developers use 1.55 (the default in Ubuntu 14.04). You can compile whatever recent version you prefer, but the example below uses 1.55 for consistency:

```bash
wget http://sourceforge.net/projects/boost/files/boost/1.55.0/boost_1_55_0.tar.gz
tar -xzvf boost_1_55_0.tar.gz
cd boost_1_55_0
./bootstrap.sh --prefix=/usr/local
./b2 install --with=all
```

## Additional Dependencies

Once you have installed gcc, python and boost, the rest of the dependencies are available through `yum`:

```bash
yum install cmake ImageMagic-c++-devel libcurl-devel libpng-devel
```

## Compiling python-sopnet

To compile and test python-sopnet, run from the root of your python-sopnet git repository:

```bash
export CMAKE_PREFIX_PATH=/usr/local
mkdir -p build
cd build
cmake ..
make
cd ../test/slices
./coresolvertest --disableSegment --disableSolution
```
## Prerequisites

As described below, testing the changes to the  [`ports` repository](https://github.com/freebsd-haskell/ports) assumes the presence of [portshaker](http://www.freshports.org/ports-mgmt/portshaker) and [poudriére](http://www.freshports.org/ports-mgmt/poudriere).  For the sake of completeness, we will briefly present their configuration as well.

### Poudriére

Poudriére a is a tool to test the packaging process and build binary packages in bulk for distribution.  It can be installed from the Ports Collection, as `ports-mgmt/poudriere`.  There can be also a `-devel` version found.

~~~~~
# cd /usr/ports/ports-mgmt/poudriere
# make install clean
~~~~~

Poudriére can work with and without `zfs(8)`, and it can also utilize `tmpfs(5)` for the better performance.  Setting up `tmpfs(5)` is highly recommended as it greatly reduces the time required for bulk builds.  Poudriére can also do builds in parallel and for different architectures, so many-core `amd64` systems are also certainly useful to have.  Once `poudriére` is installed, remember to configure it to your needs, the details will not be discussed here.

#### Creating Jails

In general, it is suggested to create jails for all combination of supported architectures and major operating system version.  Currently, they are as follows: FreeBSD 8, 9, 10 and `i386` and `amd64`.  Note that, for each major branch, the oldest supported minor version has to be picked in order to maintain ABI compatibility for the produced packages.  That is, the following jails shall be created: FreeBSD 8.4, FreeBSD 9.1, and FreeBSD 10.0 for both `i386` and `amd64`.

~~~~~
# poudriere jail -c -j 84i386 -a i386 -v 8.4-RELEASE -m ftp
# poudriere jail -c -j 84amd64 -a amd64 -v 8.4-RELEASE -m ftp
# poudriere jail -c -j 91i386 -a i386 -v 9.1-RELEASE -m ftp
# poudriere jail -c -j 91amd64 -a amd64 -v 9.1-RELEASE -m ftp
# poudriere jail -c -j 100i386 -a i386 -v 10.0-RELEASE -m ftp
# poudriere jail -c -j 100amd64 -a amd64 -v 10.0-RELEASE -m ftp
~~~~~

#### Creating a Ports Tree

...

### Portshaker

...

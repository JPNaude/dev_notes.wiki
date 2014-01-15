This page contains notes regarding my experience of getting to know and finally using the [Qt Cryptographic Architecture (QCA)](http://delta.affinix.com/qca/) with a Qt5 application.

The project website is very outdated, but the git repository is up to date and changes are still pushed regularly (as of Jan 2014).

## Getting Started 

1. Git clone it from the following repository: [git clone git://anongit.kde.org/qca.git](git clone git://anongit.kde.org/qca.git)
2. If you don't have CMake, install it from [http://www.cmake.org/](http://www.cmake.org/). I used CMAKE 2.8.12.
3. If you want documentation to be generated which is recommended since the project website is outdated, install [Doxygen](http://www.stack.nl/~dimitri/doxygen/) before running CMake.
4. Also, depending on the plugins you want to use, install their dependencies. For most plugins the [OpenSSL](http://www.openssl.org/) is enough. For Windows, download binaries [here](http://slproweb.com/products/Win32OpenSSL.html). Make sure to download the developer package. I used a package called [Win64 OpenSSL v1.0.1f](http://slproweb.com/download/Win64OpenSSL-1_0_1f.exe) (16Mb).
# Linux
There are "nightly builds" available for the following distributions:
* Ubuntu: https://ci.freerdp.com/job/freerdp-nightly-binaries/
* Debian: https://ci.freerdp.com/job/freerdp-nightly-binaries/
* Fedora: https://ci.freerdp.com/job/freerdp-nightly-rpm-mock/
* OpenSUSE: https://ci.freerdp.com/job/freerdp-nightly-rpm-build/

The nightly builds are installed into /opt/freerdp-nightly and can be installed in parallel with the distributions regular freerdp package.

# Windows
* [https://github.com/FrankFeng/Spoon-Knife/raw/master/Installer%20windows.zip](https://github.com/FrankFeng/Spoon-Knife/raw/master/Installer%20windows.zip)
* Nightlyv static builds of wfreerdp for 32 and 64 bit: https://ci.freerdp.com/job/freerdp-nightly-windows/

# Mac
* [Homebrew](http://brew.sh/) has a formula for FreeRDP.  Just ```brew install freerdp```. If you want to build the latest FreeRDP master use the --HEAD option.  Run like ``xfreerdp ...``
* [MacPorts](https://www.macports.org/) includes freerdp as well: ```sudo port install FreeRDP```.

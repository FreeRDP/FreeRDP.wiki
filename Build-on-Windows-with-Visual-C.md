# Prerequisites

* MS Visual C++ Express >= 2010 http://www.microsoft.com/visualstudio/en-us/products/2010-editions/express
* MS SDK http://www.microsoft.com/en-us/download/details.aspx?id=8279
* OpenSSL Library http://slproweb.com/products/Win32OpenSSL.html
* libusb (optional) https://github.com/libusb/libusb/wiki/Windows
* cmake http://www.cmake.org/cmake/resources/software.html
* git http://code.google.com/p/tortoisegit/
* Windows Vista or newer. It does neither build nor run on XP.

# Obtaining the source
<pre>git clone git://github.com/FreeRDP/FreeRDP.git</pre>

# Preparing the build
From the Visual Studio Command Prompt (or run `vcvarsall.bat` in a `cmd`), go to the directory where you pulled the sources and type
<pre>cmake -G<your generator> -DCHANNEL_URBDRC=OFF -H<source directory> -B<build directory></pre>
For generators see https://cmake.org/cmake/help/latest/manual/cmake-generators.7.html
Some suggestions:

1. `Ninja` (requires https://ninja-build.org/) small and fast build tool if you only require building/use something other than visual studio to edit sources like QtCreator
1. `Visual Studio <version>`: Generates Visual Studio Soltions that can be opened with the (corresponding) version of Visual Studio

Of course, you can also run `cmake-gui` that comes with the windows cmake install and point it to your sources.
See [[Build options]] for a list of options you can specify.
== Building ==
1. With `CMake`: `cmake --build <build directory>` (optional  `--target install` to install to the location specified by `CMAKE_INSTALL_PREFIX~)
1. Open the generated solution files with Visual Studio and  build it. It should build clean.

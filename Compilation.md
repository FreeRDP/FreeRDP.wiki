# Table of Contents

* [Options](#Options)
* [Dependencies](#dependencies)
* [Compilation](#compilation)
  * [Linux](#linux-specifics)
  * [Android](#android-specifics)
  * [macOS](#macos-specifics)
  * [windows](#compiling-for-visual-studio-or-windows-sdk)
  * [mingw](#compiling-for-mingw)

# Options

here are the `CMake` `option` values available to adjust compilation (along with default values)
The list is not updated regularily, so check the `CMakeLists.txt` files for `option` and `cmake_dependent_option` values

* `WITH_DEBUG_URBDRC` Dump data send/received in URBDRC channel `OFF`
* `BUILD_SHARED_LIBS` Build shared libraries `ON`
* `EXPORT_ALL_SYMBOLS` Export all symbols form library `OFF`
* `BUILD_TESTING` Build library unit tests `ON`
* `WITH_LIBRARY_VERSIONING` Use library version triplet `ON`
* `WITH_SHADOW` Compile with shadow server `ON`
* `WITH_PROXY` Compile with proxy server `ON`
* `WITH_PLATFORM_SERVER` Compile with platform server `ON`
* `WITH_PROXY_EMULATE_SMARTCARD` Compile proxy smartcard emulation `OFF`
* `WITH_PROXY_APP` Compile proxy application `ON`
* `WITH_PROXY_MODULES` Compile proxy modules `ON`
* `WITH_SMARTCARD_PCSC` Enable smartcard PCSC backend `ON`
* `WITH_OPENSC_PKCS11_LINKED` Directly link opensc-pkcs11 `OFF`
* `WITH_DEBUG_SCHANNEL` Compile support for SCHANNEL debug `OFF`
* `WITH_KRB5` Compile support for kerberos authentication. ${KRB5_DEFAULT}`
* `WITH_KRB5_NO_NTLM_FALLBACK` Do not fall back to NTLM if no kerberos ticket available OFF` WITH_KRB5 `OFF`
* `USE_UNWIND` Use unwind.h to generate backtraces `ON`
* `WITH_LODEPNG` build WinPR with PNG support `OFF`
* `WITH_LIBRARY_VERSIONING` Use library version triplet `ON`
* `BUILD_SHARED_LIBS` Build shared libraries `ON`
* `EXPORT_ALL_SYMBOLS` Export all symbols form library `OFF`
* `WITH_VERBOSE_WINPR_ASSERT` Compile with verbose WINPR_ASSERT. `ON`
* `WITH_WINPR_TOOLS` Build WinPR helper binaries `ON`
* `WITH_WINPR_DEPRECATED` Build WinPR deprecated symbols `OFF`
* `WITH_DEBUG_THREADS` Print thread debug messages, enables handle dump ${DEFAULT_DEBUG_OPTION}`
* `WITH_DEBUG_EVENTS` Print event debug messages, enables handle dump ${DEFAULT_DEBUG_OPTION}`
* `WITH_DEBUG_SYMBOLS` Pack debug symbols to installer `OFF`
* `WITH_NATIVE_SSPI` Use native SSPI modules ${NATIVE_SSPI}`
* `WITH_SMARTCARD_INSPECT` Enable SmartCard API Inspector `OFF`
* `WITH_DEBUG_MUTEX` Print mutex debug messages ${DEFAULT_DEBUG_OPTION}`
* `WITH_INTERNAL_RC4` Use compiled in rc4 functions instead of OpenSSL/MBedTLS `OFF`
* `WITH_INTERNAL_MD4` Use compiled in md4 hash functions instead of OpenSSL/MBedTLS `OFF`
* `WITH_INTERNAL_MD5` Use compiled in md5 hash functions instead of OpenSSL/MBedTLS `OFF`
* `WITH_UNICODE_BUILTIN ` Use built-in Unicode conversion (don't use system-provided libraries` `OFF`
* `SSPI_DLL` Define and export SSPI API symbols for usage as a Windows SSPI DLL replacement `OFF`
* `WITH_DEBUG_NTLM` Print NTLM debug messages ${DEFAULT_DEBUG_OPTION}`
* `WITH_DEBUG_NLA` Print authentication related debug messages. ${DEFAULT_DEBUG_OPTION}`
* `WITH_POLL` Check for and include poll.h `ON`
* `WITH_PKCS11` encryption, certificate validation, hashing functions ${PKCS11_DEFAULT}`
* `BUILD_SHARED_LIBS` Build shared libraries `ON`
* `EXPORT_ALL_SYMBOLS` Export all symbols form library `OFF`
* `BUILD_TESTING` Build library unit tests `ON`
* `WITH_LIBRARY_VERSIONING` Use library version triplet `ON`
* `UWAC_HAVE_PIXMAN_REGION` Use PIXMAN or FreeRDP for region calculations` NOT FREERDP_UNIFIED_BUILD`
* `BUILD_TESTING` Build automated tests. `ON`
* `WITH_WEBVIEW` Build with WebView support for AAD login popup browser `OFF`
* `WITH_WEBVIEW_QT` Build with QtWebEngine support for AAD login broweser popup `OFF`
* `CMAKE_COLOR_MAKEFILE` colorful CMake makefile `ON`
* `CMAKE_VERBOSE_MAKEFILE` verbose CMake makefile `ON`
* `CMAKE_POSITION_INDEPENDENT_CODE` build with position independent code (-fPIC or -fPIE` `ON`
* `WITH_DEBUG_SDL_EVENTS` [dangerous, not for release builds!] Debug SDL events `OFF`
* `WITH_DEBUG_SDL_KBD_EVENTS` [dangerous, not for release builds!] Debug SDL keyboard events `OFF`
* `WITH_WIN_CONSOLE` Build ${PROJECT_NAME} with console support `ON`
* `WITH_WINDOWS_CERT_STORE` Build ${MODULE_NAME} with additional certificate validation against windows certificate store `ON`
* `WITH_WIN_CONSOLE` Build ${MODULE_NAME} with console support `OFF`
* `WITH_PROGRESS_BAR` Build ${MODULE_NAME} with connect progress bar (Windows 7+ or 2008 R2+` `ON`
* `CMAKE_COLOR_MAKEFILE` colorful CMake makefile `ON`
* `CMAKE_VERBOSE_MAKEFILE` verbose CMake makefile `ON`
* `CMAKE_POSITION_INDEPENDENT_CODE` build with position independent code (-fPIC or -fPIE` `ON`
* `CMAKE_COLOR_MAKEFILE` colorful CMake makefile `ON`
* `CMAKE_VERBOSE_MAKEFILE` verbose CMake makefile `ON`
* `CMAKE_POSITION_INDEPENDENT_CODE` build with position independent code (-fPIC or -fPIE` `ON`
* `WITH_XINERAMA` [X11] enable xinerama `ON`
* `WITH_XEXT` [X11] enable Xext `ON`
* `WITH_XCURSOR` [X11] enalbe Xcursor `ON`
* `WITH_XV` [X11] enable Xv `ON`
* `WITH_XI` [X11] enalbe Xi `ON`
* `WITH_XRENDER` [X11] enable XRender `ON`
* `WITH_XRANDR` [X11] enable XRandR `ON`
* `WITH_XFIXES` [X11] enable Xfixes `ON`
* `WITH_CLIENT_INTERFACE` Build clients as a library with an interface `OFF`
* `WITH_CLIENT_MAC` Build native mac client `ON`
* `WITH_FUSE` Build clipboard with FUSE file copy support ${OPT_FUSE_DEFAULT}`
* `CMAKE_COLOR_MAKEFILE` colorful CMake makefile `ON`
* `CMAKE_VERBOSE_MAKEFILE` verbose CMake makefile `ON`
* `CMAKE_POSITION_INDEPENDENT_CODE` build with position independent code (-fPIC or -fPIE` `ON`
* `WITH_X11` build X11 client/server ${OPT_DEFAULT_VAL}`
* `CMAKE_INTERPROCEDURAL_OPTIMIZATION` Enable LTO linking TRUE`
* `WITH_SMARTCARD_EMULATE` Emulate smartcards instead of redirecting readers `OFF`
* `WITH_FREERDP_DEPRECATED` Build FreeRDP deprecated symbols `OFF`
* `WITH_FREERDP_DEPRECATED_COMMANDLINE` Build FreeRDP deprecated command line options `OFF`
* `BUILD_SHARED_LIBS` Build shared libraries ${LIB_DEFAULT}`
* `EXPORT_ALL_SYMBOLS` Export all symbols form library `OFF`
* `WITH_AAD` Compile with support for Azure AD authentication `ON`
* `WITH_OPENH264_LOADING` Use LoadLibrary to load openh264 at runtime `OFF`
* `WITH_VERBOSE_WINPR_ASSERT` Compile with verbose WINPR_ASSERT. `ON`
* `WITH_RDTK` build rdtk toolkit `ON`

# Dependencies

## Server and Client applications

* OpenSSL or MbedTLS for encryption/decryption

## Client

* `libusb` for raw USB redirection
* Sound (microphone and playback) requires a encoder/decoder for various formats. That can be:
    ** `FFMPEG` does all encoding/decoding
    ** Use `gsm`, `faad2`, `faac` for `GSM` and `AAC` support
    ** Use `soxr`for sound resampling 
* Video decoders (For GFX H264 and `/video` redirection support):
    ** `H264` can be supported though
        *** `OpenH264` (working only with `1.8.0` until https://github.com/cisco/openh264/issues/3476 is resolved)
        *** `FFMPEG`
* Image scalers (for `smart-sizing` and some HighDPI features of RDP)
    ** `swscale`
    ** `cairo`
* Old (Windows 7) style media redirection (deactivated by default) also requires:
    ** GStreamer (0.1 or 1.0)
* Platform/feature dependent options:
    ** Android MediaCodec (h264)
    ** Windows MediaFramework (h264)
    ** ALSA (sound)
    ** PULSE (sound)
    ** OSS (sound)
    ** CUPS (printing)
    ** FUSE (file clipboard)
    ** ICU (unicode)
    ** OPENSLES (sound)
    ** PCSC (smartcard)
    ** cJSON (AVD/AAD auth)
    ** libsdl2-ttf and libsdl2 (SDL client)

#### Legacy issues (``md4`, `md5`)

`RDP` uses a couple of legacy algorithms deep within the protocol which might lead to problems at runtime.
Ensure, that
1. `md4` and `md5` are supported by your `SSL` library
  * Also ensure you have the correct runtime configuration that allows these hashes

1. Compile in `md4` or `md5` with `WITH_INTERNAL_MD4` or `WITH_INTERNAL_MD5`

# Compilation 

First, you'll need to get the sources. Everything below assumes you'll have checked out the FreeRDP sources and you're now in the source dir:

```
git clone https://github.com/FreeRDP/FreeRDP.git
cd FreeRDP
```

## Linux Specifics

### Build a Flatpak

#### Dependencies

* Install `flatpak` and configure "flathub.org":https://flatpak.org/setup/
  * Install `flatpak install flathub org.freedesktop.Platform//19.08`
  * Install `flatpak install flathub org.freedesktop.Platform.ffmpeg-full//19.08`
  * Install `flatpak install flathub org.freedesktop.Sdk//19.08`

#### Compilation

* Run `flatpak-builder --repo=repo <build dir> packaging/flatpak/com.freerdp.FreeRDP.json` from the checkout root
* For a easy to install package run `flatpak build-bundle repo com.freerdp.FreeRDP.flatpak com.freerdp.FreeRDP --runtime-repo=https://flathub.org/repo/flathub.flatpakrepo`


#### Installation
* `flatpak install com.freerdp.FreeRDP.flatpak` for bundle

### Traditional packages (`deb` and `rpm`)

#### Nightly build for debian based systems

`sudo apt build-dep freerdp-x11` or `sudo apt build-dep freerdp2-x11`

`ln -s packaging/deb/freerdp-nightly debian`
`dpkg-buildpackage`

#### Install the suggested base dependencies:

_debian based_

```
sudo apt-get install ninja-build build-essential git-core debhelper cdbs dpkg-dev autotools-dev cmake pkg-config xmlto libssl-dev docbook-xsl xsltproc libxkbfile-dev libx11-dev libwayland-dev libxrandr-dev libxi-dev libxrender-dev libxext-dev libxinerama-dev libxfixes-dev libxcursor-dev libxv-dev libxdamage-dev libxtst-dev libcups2-dev libpcsclite-dev libasound2-dev libpulse-dev libjpeg-dev libgsm1-dev libusb-1.0-0-dev libudev-dev libdbus-glib-1-dev uuid-dev libxml2-dev libgstreamer1.0-dev libgstreamer0.10-dev libgstreamer-plugins-base1.0-dev libgstreamer-plugins-base0.10-dev libfaad-dev libfaac-dev libsdl2-dev libsdl2-tty-dev libcjson-dev libpkcs11-helper1-dev
```

Building 2.10.0 or `master` requires:

`sudo apt-get install libavutil-dev libavcodec-dev libavresample-dev`

_rhel based_

```
sudo yum install gcc cmake ninja-build openssl-devel libX11-devel libXext-devel libXinerama-devel libXcursor-devel \
  libXi-devel libXdamage-devel libXv-devel libxkbfile-devel alsa-lib-devel cups-devel ffmpeg-devel glib2-devel libusb-devel \
  faad2-devel pulseaudio-libs-devel gsm-devel faac-devel
```

_Fedora 38 and close relatives_

```
sudo dnf -y install ninja-build cups-devel dbus-glib-devel dbus-devel systemd-devel libuuid-devel pulseaudio-libs-devel gcc-c++ libXrandr-devel \
  faac faac-devel faad2-devel gsm-devel gcc cmake openssl-devel libX11-devel libXext-devel libXinerama-devel libXcursor-devel \
  libXi-devel libXdamage-devel libXv-devel libxkbfile-devel alsa-lib-devel cups-devel ffmpeg-devel glib2-devel libusb-devel
```

Optionally, you can install the following dependencies:

_debian based_

`sudo apt-get install libcunit1-dev libdirectfb-dev xmlto doxygen libxtst-dev`

where cunit is for the unit tests, directfb is for dfreerdp, xmlto is for man pages, and doxygen for API documentation.

#### Generating makefiles using cmake:

FreeRDP uses cmake to create the Makefiles necessary to build the project. The following cmake command turns on some common options (including USB redirect, various audio codecs, and sound subsystems)

`cmake -GNinja -DCHANNEL_URBDRC=ON -DWITH_DSP_FFMPEG=ON -DWITH_CUPS=ON -DWITH_PULSE=ON  -DWITH_FAAC=ON -DWITH_FAAD2=ON -DWITH_GSM=ON -B<your build directory> -H<your FreeRDP source directory>`

Review the output of your cmake command *carefully*: if you're hoping to use a feature of FreeRDP, cmake must have that feature turned on (typically with a `-DWITH_XXX=ON`), and it also must find all the necessary files for that feature to be built. This will often include extra -dev or -devel packages which provide specific header files for the compilers used.
At this point, you can use `ccmake <your build directory>` to reviews the build options selected and change them to your liking.

### Build:

`cmake --build <your build directory>` will compile the project for you 

If you are using Eclipse, you can also generate Eclipse project files:

`cmake -G "Eclipse CDT4 - Unix Makefiles" -DCMAKE_BUILD_TYPE=Debug <your build directory>`

See "Build Options":https://github.com/FreeRDP/FreeRDP/wiki/Build-Options for a list of options.


### Install:

`cmake --build <your build directory> --target install` will install FreeRDP on your system

with `cmake --build <your build directory> --target package` you can create tarballs for deployment.

You should now have `xfreerdp` installed in `/usr/local/bin`:

```
awake@envy:~$ which xfreerdp
/usr/local/bin/xfreerdp
```

And you should be able to review the build flags actually determined during the compilation:

```
awake@envy:~$ xfreerdp /buildconfig
This is FreeRDP version 2.0.0-dev3 (4d0876fcc)
Build configuration: BUILD_TESTING=OFF BUILTIN_CHANNELS=ON HAVE_AIO_H=1 HAVE_EXECINFO_H=1 HAVE_FCNTL_H=1 HAVE_INTTYPES_H=1 HAVE_JOURNALD_H=TRUE HAVE_MATH_C99_LONG_DOUBLE=1 HAVE_POLL_H=1 HAVE_PTHREAD_MUTEX_TIMEDLOCK=ON HAVE_PTHREAD_MUTEX_TIMEDLOCK_LIB=1 HAVE_PTHREAD_MUTEX_TIMEDLOCK_SYMBOL= HAVE_SYSLOG_H=1 HAVE_SYS_EVENTFD_H=1 HAVE_SYS_FILIO_H= HAVE_SYS_MODEM_H= HAVE_SYS_SELECT_H=1 HAVE_SYS_SOCKIO_H= HAVE_SYS_STRTIO_H= HAVE_SYS_TIMERFD_H=1 HAVE_TM_GMTOFF=1 HAVE_UNISTD_H=1 HAVE_XI_TOUCH_CLASS=1 WITH_ALSA=ON WITH_CCACHE=ON WITH_CHANNELS=ON WITH_CLIENT=ON WITH_CLIENT_AVAILABLE=1 WITH_CLIENT_CHANNELS=ON WITH_CLIENT_CHANNELS_AVAILABLE=1 WITH_CLIENT_COMMON=ON WITH_CLIENT_INTERFACE=OFF WITH_CUPS=OFF WITH_DEBUG_ALL=OFF WITH_DEBUG_CAPABILITIES=OFF WITH_DEBUG_CERTIFICATE=OFF WITH_DEBUG_CHANNELS=OFF WITH_DEBUG_CLIPRDR=OFF WITH_DEBUG_DVC=OFF WITH_DEBUG_KBD=OFF WITH_DEBUG_LICENSE=OFF WITH_DEBUG_MUTEX=OFF WITH_DEBUG_NEGO=OFF WITH_DEBUG_NLA=OFF WITH_DEBUG_NTLM=OFF WITH_DEBUG_RAIL=OFF WITH_DEBUG_RDP=OFF WITH_DEBUG_RDPDR=OFF WITH_DEBUG_RDPEI=OFF WITH_DEBUG_REDIR=OFF WITH_DEBUG_RFX=OFF WITH_DEBUG_RINGBUFFER=OFF WITH_DEBUG_SCARD=OFF WITH_DEBUG_SND=OFF WITH_DEBUG_SVC=OFF WITH_DEBUG_SYMBOLS=OFF WITH_DEBUG_THREADS=OFF WITH_DEBUG_TIMEZONE=OFF WITH_DEBUG_TRANSPORT=OFF WITH_DEBUG_TSG=OFF WITH_DEBUG_TSMF=OFF WITH_DEBUG_WND=OFF WITH_DEBUG_X11=OFF WITH_DEBUG_X11_CLIPRDR=OFF WITH_DEBUG_X11_LOCAL_MOVESIZE=OFF WITH_DEBUG_XV=OFF WITH_DIRECTFB=OFF WITH_DSP_EXPERIMENTAL=OFF WITH_DSP_FFMPEG=ON WITH_EVENTFD_READ_WRITE=1 WITH_FAAC=ON WITH_FAAD2=OFF WITH_FFMPEG=TRUE WITH_FFMPEG=TRUE WITH_GFX_H264=ON WITH_GPROF=OFF WITH_GSM=OFF WITH_GSSAPI=OFF WITH_GSTREAMER_0_10=OFF WITH_GSTREAMER_1_0=OFF WITH_ICU=OFF WITH_IPP=OFF WITH_JPEG=OFF WITH_LAME=OFF WITH_LIBRARY_VERSIONING=ON WITH_LIBSYSTEMD=ON WITH_MACAUDIO=OFF WITH_MACAUDIO=OFF WITH_MACAUDIO_AVAILABLE=0 WITH_MANPAGES=ON WITH_MBEDTLS=OFF WITH_OPENH264=OFF WITH_OPENSLES=OFF WITH_OPENSSL=ON WITH_OSS=ON WITH_PCSC=OFF WITH_PROFILER=OFF WITH_PULSE=ON WITH_SAMPLE=OFF WITH_SANITIZE_ADDRESS=OFF WITH_SANITIZE_ADDRESS_AVAILABLE=1 WITH_SANITIZE_MEMORY=OFF WITH_SANITIZE_MEMORY_AVAILABLE=1 WITH_SANITIZE_THREAD=OFF WITH_SANITIZE_THREAD_AVAILABLE=1 WITH_SERVER=OFF WITH_SERVER_INTERFACE=ON WITH_SMARTCARD_INSPECT=OFF WITH_SSE2=ON WITH_THIRD_PARTY=OFF WITH_URBDRC_CLIENT=ON WITH_VALGRIND_MEMCHECK=OFF WITH_VALGRIND_MEMCHECK_AVAILABLE=1 WITH_WAYLAND=OFF WITH_X11=ON WITH_X264=OFF WITH_XCURSOR=ON WITH_XEXT=ON WITH_XFIXES=ON WITH_XI=ON WITH_XINERAMA=ON WITH_XKBFILE=ON WITH_XRANDR=OFF WITH_XRENDER=ON WITH_XSHM=ON WITH_XV=ON WITH_ZLIB=ON
Build type:          Debug
CFLAGS:               -fPIC -Wall -Wno-unused-result -Wno-unused-but-set-variable -Wno-deprecated-declarations -fvisibility=hidden -Wimplicit-function-declaration -Wredundant-decls -g
Compiler:            GNU, 8.1.1
Target architecture: x64
```

Plugins are installed in `/usr/local/lib(64)/freerdp`:

```
awake@envy:/usr/local/lib64/freerdp$ ls
ibaudin-client-alsa.so  libdisp-client.so   libgeometry-client.so  librdpgfx-client.so       librdpsnd-client-oss.so       libtsmf-client-ffmpeg-decoder.so  libvideo-client.so
libaudin-client-oss.so   libdrive-client.so  libparallel-client.so  librdpsnd-client-alsa.so  libserial-client.so           libtsmf-client-oss-audio.so
libaudin-client.so       libecho-client.so   librdpei-client.so     librdpsnd-client-fake.so  libtsmf-client-alsa-audio.so  libtsmf-client.so
```

After launching FreeRDP at least once, `~/.freerdp` will be created to store known hosts:

```
awake@envy:~/.freerdp$ ls
cacert  known_hosts
```

CA certificates can be added to `~/.freerdp/cacert` for additional trusted CAs.

#### Uninstall:

To uninstall by deleting all created files run:

`sudo xargs rm < install_manifest.txt`

## Android specifics

1. Builds have been tested on linux hosts, so your mileage on MacOS and Windows may vary (please add additional instructions here if you are using such a build host)
2. Android SDK and NDK need to be installed


To build first simply run:
```
./scripts/android-build-freerdp.sh \
  --ndk <path_to_ndk> \
  --sdk <path_to_sdk> \
  --openh264-ndk <path_to_ndk_15c> \
  --conf android-build-release.conf
```
for the native dependency build and then open the project in AndroidStudio / run `./gradlew` just like with any other android project.

## macOS Specifics

### Using a package manager (xfreerdp)

If you're using MacPorts then just install FreeRDP port:

`sudo port install FreeRDP`

FreeRDP is now available as a homebrew recipe.

`brew install freerdp`

Use it like `xfreerdp ...`

### Compiling from sources (native client)

* check out the linux source compile below, the `cmake` command lines apply 1:1 to [mingw](#compiling-for-mingw)
you need to adjust the `toolchain` file with the proper paths to your compiler and set the target architecture.
*for universal binaries you need to add all architectures to [CMAKE_OSX_ARCHITECTURES](https://cmake.org/cmake/help/latest/variable/CMAKE_OSX_ARCHITECTURES.html)

below here older, more specific instructions (might be outdated):

1. You'll need cmake in order to build from source.
2. You need OpenSSL (with development headers)
3. You need FFMPEG (swscale, H264, AAC)
4. You need cjson (for AzureAD PAA authentication)

Install it if you don't have it already, then to make a universal binary build, use:

`cmake -DCMAKE_OSX_ARCHITECTURES:STRING=i386;x86_64 -DCMAKE_INSTALL_PREFIX=<installdir> -B<builddir> -S<sourcedir> && cmake --build <builddir> && cmake --install <builddir>`

To make a 64-bit only binary:

`cmake -DCMAKE_OSX_ARCHITECTURES:STRING=x86_64 -DCMAKE_INSTALL_PREFIX=<installdir> -B<builddir> -S<sourcedir> && cmake --build <builddir> && cmake --install <builddir>`

### OpenSSL in MacOS

If you've got CMake error about OpenSSL

```
CMake Error at /usr/local/Cellar/cmake/3.11.1/share/cmake/Modules/FindPackageHandleStandardArgs.cmake:137 (message):
  Could NOT find OpenSSL, try to set the path to OpenSSL root folder in the
  system variable OPENSSL_ROOT_DIR (missing: OPENSSL_INCLUDE_DIR)
Call Stack (most recent call first):
  /usr/local/Cellar/cmake/3.11.1/share/cmake/Modules/FindPackageHandleStandardArgs.cmake:378 (_FPHSA_FAILURE_MESSAGE)
  cmake/FindOpenSSL.cmake:333 (find_package_handle_standard_args)
```

try to setup OpenSSL environment variables while configuring build. For example, using OpenSSL libraries from Homebrew:

```
export PKG_CONFIG_PATH=$(brew --prefix)/opt/openssl/lib/pkgconfig
cmake .
cmake --build .
```

## Compiling for Visual Studio or Windows SDK

### Prerequisites

* Visual Studio or Windows SDK
* "meson":https://mesonbuild.com/ (also contains 'ninja')
* "cmake":https://cmake.org/
* "nasm":https://www.nasm.us
* "perl":https://www.perl.org
* "openh264":https://www.openh264.org/ (optional, but highly recommended for GFX-AVC modes)
* "openssl":https://www.openssl.org
* "libusb":https://github.com/libusb/libusb/releases (how-to: "configure/disable":https://github.com/FreeRDP/FreeRDP/issues/7225#issuecomment-899726682)
* "freerdp":https://github.com/FreeRDP/FreeRDP

### Obtaining the source

This will check out current master of dependencies. If specific 
```
git clone https://github.com/cisco/openh264.git -b<branch|tag>
git clone https://github.com/openssl/openssl.git -b<branch|tag>
git clone https://github.com/FreeRDP/freerdp.git -b<branch|tag>
```

### Preparing the build

* Start a visual studio command prompt (or windows sdk prompt) (`vcvars_all.bat`)
** Ensure the correct environment is used (32 or 64 bit)
* Add `meson`, `nasm`, `perl` and `cmake` binary directories to the path (e.g. `set PATH=c:\program files\cmake\bin;%PATH%`, ...)

### Building

#### OpenH264

```
meson setup <path to source> <path to build directory>
meson configure <path to build directory> -Dprefix=<path to install directory> -Dbuildtype=release
ninja install
```

#### OpenSSL

```
cd  <path to build directory>
perl <path to source>/Configure shared --prefix=<path to install directory> VC-WIN32 (or `VC-WIN64A` for 64 bit builds)
nmake depend
nmake install_dev
```

#### FFMPEG

TODO

#### FreeRDP

```
cmake -GNinja -B<path to build dir> -H<path to source> -DCMAKE_INSTALL_PREFIX=<path to install directory> -DCMAKE_BUILD_TYPE=Release
cmake --build <path to build dir> --target install
```

* "Windows with Visual C 2010":/FreeRDP/FreeRDP/wiki/Build-on-Windows-with-Visual-C---2010
* "Windows Visual C 2012":/FreeRDP/FreeRDP/wiki/Build-on-Windows-Visual-C---2012-(32-and-64-bit)

## Compiling for MINGW

1. Install dependencies and compilers for mingw 
2. Create a toolchain file for `CMake` to pick up libraries/compilers https://cmake.org/cmake/help/book/mastering-cmake/chapter/Cross%20Compiling%20With%20CMake.html (fedora has `mingw64-cmake` doing that for you)
3. `cmake -GNinja -B<builddir> -S<sourcedir> -DCMAKE_TOOLCHAIN_FILE=<toolchain.cmake> -DCMAKE_INSTALL_PREFIX=<install prefix>`
3. `cmake --build <builddir> --target install`

### Fedora build

with Fedora it is quite easy to do, just run
```
sudo dnf install mingw64-zlib.noarch mingw64-winpthreads.noarch mingw64-pixman.noarch mingw64-openssl.noarch mingw64-libstdc++.x86_64 mingw64-libgcc.x86_64 mingw64-jsoncpp.noarch mingw64-SDL2.noarch mingw64-SDL2_ttf.noarch mingw64-crt.noarch mingw64-fontconfig.noarch mingw64-gsm.noarch mingw64-harfbuzz.noarch mingw64-gcc-c++.x86_64 mingw64-gcc.x86_64 mingw64-libgcc.x86_64

mingw64-cmake -GNinja -DCMAKE_INSTALL_PREFIX=<your install path> -DCMAKE_BUILD_TYPE=Release -Bmingw64/cJSON -S<cJSON source> -DENABLE_CJSON_TEST=OFF -DBUILD_SHARED_AND_STATIC_LIBS=ON
cmake --build mingw64/cJSON --target install

mingw64-cmake -GNinja -DCMAKE_INSTALL_PREFIX=<your install path> -DCMAKE_BUILD_TYPE=Release -Bmingw64/freerdp -S<freerdp source> -DCMAKE_PREFIX_PATH="<your install path>;/usr/x86_64-w64-mingw32/sys-root/mingw"
cmake --build mingw64/freerdp --target install
```

### Debian build

#### Build OpenSSL

to build the library static add `no-shared` to the `Configure` options

```
git clone -b openssl-3.1.1 https://github.com/openssl/openssl.git
cd openssl
./Configure mingw64 --cross-compile-prefix=x86_64-w64-mingw32- --prefix=<your install path>
make -j build_sw
make -j install_sw
```

#### Toolchain file for debian (mingw64)

```
SET(CMAKE_SYSTEM_NAME Windows)

SET(CMAKE_C_COMPILER /usr/bin/x86_64-w64-mingw32-gcc)
SET(CMAKE_CXX_COMPILER /usr/bin/x86_64-w64-mingw32-g++)
SET(CMAKE_RC_COMPILER_INIT /usr/bin/x86_64-w64-mingw32-windres)
SET(CMAKE_RC_COMPILER /usr/bin/x86_64-w64-mingw32-windres)
SET(CMAKE_AR /usr/bin/x86_64-w64-mingw32-ar)
SET(CMAKE_C_COMPILER_AR /usr/bin/x86_64-w64-mingw32-ar)
SET(CMAKE_CXX_COMPILER_AR /usr/bin/x86_64-w64-mingw32-ar)
SET(CMAKE_RANLIB /usr/bin/x86_64-w64-mingw32-ranlib)
SET(CMAKE_C_COMPILER_RANLIB /usr/bin/x86_64-w64-mingw32-ranlib)
SET(CMAKE_CXX_COMPILER_RANLIB /usr/bin/x86_64-w64-mingw32-ranlib)
SET(CMAKE_LINKER /usr/bin/x86_64-w64-mingw32-ld)
SET(CMAKE_NM /usr/bin/x86_64-w64-mingw32-nm)
SET(CMAKE_READELF /usr/bin/x86_64-w64-mingw32-readelf)
SET(CMAKE_OBJCOPY /usr/bin/x86_64-w64-mingw32-objcopy)
SET(CMAKE_OBJDUMP /usr/bin/x86_64-w64-mingw32-objdump)

SET(CMAKE_SYSROOT /usr/x86_64-w64-mingw32)
```

#### Build cJSON

Build static and shared libs in one go

```
git clone --depth 1 -b v1.7.16 https://github.com/DaveGamble/cJSON.git
cmake -GNinja -DCMAKE_TOOLCHAIN_FILE=<full path to toolchain.cmake> -B cJSON-build -S cJSON -DCMAKE_BUILD_TYPE=Release -DENABLE_CJSON_TEST=OFF -DBUILD_SHARED_AND_STATIC_LIBS=ON -DCMAKE_INSTALL_PREFIX=<your install path>
cmake --build cJSON-build --target install
```

#### Build SDL2

Build static and shared libs in one go

```
git clone --depth 1 -b release-2.28.1 https://github.com/libsdl-org/SDL.git
cmake -GNinja -DCMAKE_TOOLCHAIN_FILE=<full path to toolchain.cmake> -B SDL-build -S SDL -DCMAKE_BUILD_TYPE=Release -DSDL_TEST=OFF -DSDL_TESTS=OFF -DSDL_STATIC_PIC=ON -DCMAKE_INSTALL_PREFIX=<your install path>
cmake --build SDL-build --target install
```

#### Build SDL2_ttf

to build a static library add `-DBUILD_SHARED_LIBS=OFF` 

```
git clone --depth 1 --shallow-submodules --recurse-submodules -b release-2.20.2 https://github.com/libsdl-org/SDL_ttf.git
cmake -GNinja -DCMAKE_TOOLCHAIN_FILE=<full path to toolchain.cmake> -B SDL_ttf-build -S SDL_ttf -DCMAKE_BUILD_TYPE=Release -DSDL2TTF_HARFBUZZ=ON -DSDL2TTF_FREETYPE=ON -DSDL2TTF_VENDORED=ON -DFT_DISABLE_ZLIB=OFF -DSDL2TTF_SAMPLES=OFF -DCMAKE_INSTALL_PREFIX=<your install path>
cmake --build SDL_ttf-build --target install
```

#### libusb (optional)

```
git clone -b v1.0.26 https://github.com/libusb/libusb.git

TODO
```

#### FFMPEG (optional)

```
git clone --depth 1 -b n6.0 https://github.com/FFmpeg/FFmpeg.git

TODO
```

#### openh264 (optional)

```
git clone --depth 1 -b v2.3.1 https://github.com/cisco/openh264.git

TODO
```

#### Build FreeRDP

* Disable USB with `-DCHANNEL_URBDRC=OFF` ([libusb](#libusb-optional) required for `ON`)
* Enable OpenH264 with `-DWITH_OPENH264=ON`
* Enable FFMPEG with `-DWITH_FFMPEG=ON -DWITH_SWSCALE=ON -DWITH_DSP_FFMPEG=ON`
* Build static binaris/libraries with `-DBUILD_SHARED_LIBS=OFF` 

NOTE: Check your c++ compiler/libs are up to date, the ones shipped with debian 12 might lack some features. In that case disable our C++ projecst with `-DWITH_CLIENT_SDL=OFF -DWITH_PROXY_MODULES=OFF`

```
git clone --depth 1 https://github.com/freerdp/freerdp.git
cmake -GNinja -DCMAKE_TOOLCHAIN_FILE=<full path to toolchain.cmake> -B freerdp-build -S freerdp -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=<your install path> -DWITH_SERVER=ON -DWITH_SAMPLE=ON -DWITH_PLATFORM_SERVER=OFF -DUSE_UNWIND=OFF
cmake --build SDL_ttf-build --target install
```

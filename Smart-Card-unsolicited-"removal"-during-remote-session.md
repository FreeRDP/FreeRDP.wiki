Hello,

The problem is about Smart Card integration with windows server services.
So before describing the problem I would like to note some points;
1. The Smart Card CSP driver is Athena IDProtect (NXP), version 6.45 or 7.60 or 6.45 + 7.60 mini driver
3. Recently we were asked to replace all out Smart Cards to Type A.

Problem Description: 

1. The use of freeRDP is through Linux (Kernel 5.15 or 5.18) and we came across the following problem:
While connecting to Windows server (2012 to 2019) the session disconnects after a minute or two.
After I have investigated the problem it appears that the problem occurs only when the "Smart Card Removal" service is in "Started" mode.

The problem effects both Smart card types.

Also we have found that the problem is not new at all but had different effect in an earlier version of freeRDP. User session which have been disconnect without signing out will have the same symptom as above after reconnecting the server. To resolve the issue we had to sign out the user's session and reconnect.
We have now discovered that if the "Smart Card Removal" service is down the problem no longer exists.

2. Another problem I have found to happen is that after idle timeout has reached the session gets locked but it is now failed to recognize that any Smart Card is inserted so one have to disconnect and reconnect the server again which is troublesome. 

To reproduce the problems described below you will need to open a connection to a Windows server remote desktop using a Smart Card Type A or B with IDProtect version 7.60 driver for linux.

The minimal parameters used are /smartcard /smartcard-logon and -sec-nla.

Scenario 1 - Session disconnects after 1-2 min.

Make sure the "Smart Card" and "Smart Card Removal" services are in automatic mode and initiate a connection to the RDS server. 
Look at the services from the previous note and make a note if they are still down. 
Wait for 1-2 min. the session should disconnect without any user intervention.
Expected Behavior - 1. After initiating RDP connection to the server both services should go into "running" state. The session should stay intact until and idle timeout or session disconnect timeout has arrived.
2. Session should disconnect upon removal of Smart Card.


 
Scenario 2 – Session "lost" Smart card after idle time out has reached.

Make sure the "Smart Card" service is in automatic mode and the "Smart Card Removal" service is in disable mode.
Initiate a connection to the RDS server.
Open the "Local Group Policy Editor" on the Windows server
go to Computer Configuration ==> Windows Settings ==> Security Settings ==> Local Policies ==> Security Options"
Set "Interactive logon: Machine inactivity limit" to your desired time out in seconds.

Create an RDP connection to the Windows Server and wait for the amount of time you have configure on the previous paragraph to pass. 
After the desktop is locked try to sign in again with "Smart Card" 

Expected Behavior - User should be able to sign in again with the same "Smart Card" without disconnect the session and reconnect.


**Application details**
* FreeRDP version – 3.0.0-dev (693985b73)
* Command line used - 
* Output of `xfreerdp /buildconfig`
This is FreeRDP version 3.0.0-dev (693985b73)
Build configuration: BUILD_TESTING=OFF HAVE_AIO_H=1 HAVE_EXECINFO_H=1 HAVE_FCNTL_H=1 HAVE_GETLOGIN_R=1 HAVE_GETPWUID_R=1 HAVE_INTTYPES_H=1 HAVE_POLL_H=1 HAVE_PTHREAD_MUTEX_TIMEDLOCK_LIB=1 HAVE_PTHREAD_MUTEX_TIMEDLOCK_LIBS= HAVE_PTHREAD_MUTEX_TIMEDLOCK_SYMBOL=1 HAVE_STDBOOL_H=1 HAVE_STDINT_H=1 HAVE_STRNDUP=1 HAVE_SYSLOG_H=1 HAVE_SYS_EVENTFD_H=1 HAVE_SYS_FILIO_H= HAVE_SYS_SELECT_H=1 HAVE_SYS_SOCKIO_H= HAVE_SYS_TIMERFD_H=1 HAVE_TM_GMTOFF=1 HAVE_UNISTD_H=1 HAVE_UNWIND_H=1 HAVE_XI_TOUCH_CLASS=1 WITH_ADD_PLUGIN_TO_RPATH=OFF WITH_ALSA=ON WITH_CAIRO=ON WITH_CCACHE=ON WITH_CHANNELS=ON WITH_CLANG_FORMAT=ON WITH_CLIENT=ON WITH_CLIENT_AVAILABLE=1 WITH_CLIENT_CHANNELS=ON WITH_CLIENT_CHANNELS_AVAILABLE=1 WITH_CLIENT_COMMON=ON WITH_CLIENT_INTERFACE=OFF WITH_CUPS=ON WITH_DEBUG_ALL=OFF WITH_DEBUG_CAPABILITIES=OFF WITH_DEBUG_CERTIFICATE=OFF WITH_DEBUG_CHANNELS=OFF WITH_DEBUG_CLIPRDR=OFF WITH_DEBUG_DVC=OFF WITH_DEBUG_EVENTS=OFF WITH_DEBUG_KBD=OFF WITH_DEBUG_LICENSE=OFF WITH_DEBUG_MUTEX=OFF WITH_DEBUG_NEGO=OFF WITH_DEBUG_NLA=OFF WITH_DEBUG_NTLM=OFF WITH_DEBUG_RAIL=OFF WITH_DEBUG_RDP=OFF WITH_DEBUG_RDPDR=OFF WITH_DEBUG_RDPEI=OFF WITH_DEBUG_RDPGFX=OFF WITH_DEBUG_REDIR=OFF WITH_DEBUG_RFX=OFF WITH_DEBUG_RINGBUFFER=OFF WITH_DEBUG_SCARD=OFF WITH_DEBUG_SND=OFF WITH_DEBUG_SVC=OFF WITH_DEBUG_SYMBOLS=OFF WITH_DEBUG_THREADS=OFF WITH_DEBUG_TIMEZONE=OFF WITH_DEBUG_TRANSPORT=OFF WITH_DEBUG_TSG=OFF WITH_DEBUG_TSMF=OFF WITH_DEBUG_TSMF_AVAILABLE=0 WITH_DEBUG_URBDRC=OFF WITH_DEBUG_WND=OFF WITH_DEBUG_X11=OFF WITH_DEBUG_X11_CLIPRDR=OFF WITH_DEBUG_X11_LOCAL_MOVESIZE=OFF WITH_DEBUG_XV=OFF WITH_DSP_EXPERIMENTAL=OFF WITH_DSP_FFMPEG=OFF WITH_DSP_FFMPEG_AVAILABLE=0 WITH_EVENTFD_READ_WRITE=1 WITH_FAAC=OFF WITH_FAAD2=OFF WITH_FFMPEG=OFF WITH_FREERDP_DEPRECATED=OFF WITH_FUSE=ON WITH_FUSE3=ON WITH_GFX_H264=ON WITH_GPROF=OFF WITH_GSM=ON WITH_GSSAPI=OFF WITH_GSTREAMER_0_10=OFF WITH_GSTREAMER_1_0=ON WITH_ICU=OFF WITH_IPP=OFF WITH_JPEG=ON WITH_KRB5=ON WITH_LAME=ON WITH_LIBRARY_VERSIONING=ON WITH_LIBSYSTEMD=OFF WITH_MACAUDIO=OFF WITH_MACAUDIO_AVAILABLE=0 WITH_MANPAGES=ON WITH_MBEDTLS=OFF WITH_NATIVE_SSPI=OFF WITH_OPENCL=OFF WITH_OPENH264=TRUE WITH_OPENH264=TRUE WITH_OPENH264_LOADING=ON WITH_OPENSLES=OFF WITH_OPENSSL=ON WITH_OSS=ON WITH_PAM=ON WITH_PCSC=ON WITH_PKCS11=OFF WITH_POLL=ON WITH_PROFILER=OFF WITH_PROXY=ON WITH_PROXY_APP=ON WITH_PROXY_EMULATE_SMARTCARD=OFF WITH_PROXY_MODULES=ON WITH_PULSE=ON WITH_RDTK=ON WITH_SAMPLE=OFF WITH_SANITIZE_ADDRESS=OFF WITH_SANITIZE_ADDRESS_AVAILABLE=1 WITH_SANITIZE_MEMORY=OFF WITH_SANITIZE_MEMORY_AVAILABLE=1 WITH_SANITIZE_THREAD=OFF WITH_SANITIZE_THREAD_AVAILABLE=1 WITH_SERVER=ON WITH_SERVER_CHANNELS=ON WITH_SERVER_INTERFACE=ON WITH_SHADOW=ON WITH_SMARTCARD_EMULATE=OFF WITH_SMARTCARD_INSPECT=OFF WITH_SMARTCARD_PCSC=ON WITH_SOXR=ON WITH_SPNEGO=OFF WITH_SSE2=ON WITH_SWSCALE=OFF WITH_THIRD_PARTY=OFF WITH_VAAPI=OFF WITH_VAAPI_AVAILABLE=0 WITH_VALGRIND_MEMCHECK=OFF WITH_VALGRIND_MEMCHECK_AVAILABLE=1 WITH_VERBOSE_WINPR_ASSERT=ON WITH_VIDEO_FFMPEG=OFF WITH_VIDEO_FFMPEG_AVAILABLE=0 WITH_WAYLAND=OFF WITH_WINPR_DEPRECATED=OFF WITH_WINPR_TOOLS=ON WITH_X11=ON WITH_X264=OFF WITH_XCURSOR=ON WITH_XDAMAGE=ON WITH_XEXT=ON WITH_XFIXES=ON WITH_XI=ON WITH_XINERAMA=ON WITH_XKBFILE=ON WITH_XRANDR=ON WITH_XRENDER=ON WITH_XSHM=ON WITH_XTEST=ON WITH_XV=OFF WITH_ZLIB=ON
Build type:          Release
CFLAGS:               -fPIC -Wall -fvisibility=hidden -Wimplicit-function-declaration -Wredundant-decls -fno-omit-frame-pointer
Compiler:            GNU, 9.4.0
Target architecture: x64

* OS version connecting to (server side)
2012-2019

* If available the log output from a run with `/log-level:trace 2>&1 | tee log.txt` 
Two log files are attached in the zipped file:
1.	log_session_disconnect.txt – In this session I have initiated a connection to a RDP server. The "Smart Card Removal" services was not running (although on automatic mode) so I have started it and after a minute or so the session crashed.
2.	log_rds_server_lock_no_sc.txt – In this sessions I have initiated a connection to RDP server. The "Smart Card" service was not running. I waited for 15 min (until the idle time out arrived) for a locked session. I had the option to re-sign with the Smart Card but I got an error that container could not be found. 
Through another server I have start the "Smart Card" service and after a few seconds I was able to sign in the server.


[freeRDP.zip](https://github.com/FreeRDP/FreeRDP/files/9497987/freeRDP.zip)

To get the password for the zipped file, please contact me on mayerb at smartsoft dot co dot il



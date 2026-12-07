# Software downloads and required modifications

Development baseline: DEC AlphaStation 255, OpenVMS Alpha V7.3-1, DECwindows Motif V1.2-6, Compaq TCP/IP V5.3-18. First successful VNC session: 7 December 2026.

## Original packages

These are the original download URLs recorded during the development session. The Digiater archive indexes were checked when preparing this document; the binary archives were not downloaded again or checksum-verified. The x11vnc mirror URL is preserved from the original session, not newly verified.

| Package | Original download | Archive/reference |
|---|---|---|
| Alexey Chupahin's X11VNC 0.9.4 OpenVMS port | [X11VNC-0_9_4.ZIP](https://vaxvms.org/X11VNC-0_9_4.ZIP) | [OpenVMS Ports catalogue entry](https://de.openvms.org/OpenVMS-Ports/detail.php?id=39) |
| MadGoat Make MMK 3.9-9 | [mmk.zip](https://www.digiater.nl/openvms/freeware/v70/mmk/mmk.zip) | [Freeware V7 MMK directory](https://www.digiater.nl/openvms/freeware/v70/mmk/) |
| zlib 1.2.3 | [zlib-1_2_3.zip](https://www.digiater.nl/openvms/decus/vmslt06a/vu/zlib-1_2_3.zip) | [DECUS archive index](https://www.digiater.nl/openvms/decus/vmslt06a/vu/) |
| IJG JPEG 6b | [libjpeg-6b-vms.zip](https://www.digiater.nl/openvms/decus/vmslt02a/vu/libjpeg-6b-vms.zip) | [DECUS archive index](https://www.digiater.nl/openvms/decus/vmslt02a/vu/) |
| LibVNCServer and LibVNCClient | Bundled within the original X11VNC archive | [Upstream project](https://github.com/LibVNC/libvncserver) |

Historical original port URL: [fafner.dyndns.org X11VNC archive](http://fafner.dyndns.org/~alexey/X11VNC-0_9_4.ZIP). Availability unverified. Do not substitute a modern upstream X11VNC or LibVNCServer source tree and expect these historical VMS build instructions to work unchanged.

Windows-side tools: [TightVNC](https://www.tightvnc.com/download.php), [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html), and [Xming](https://sourceforge.net/projects/xming/) (optional for separate X11 applications). Exact Windows installer versions/URLs were not recorded here; Xming is not required for VNC desktop sharing.

Installed OpenVMS C compiler, DECwindows headers/libraries and TCP/IP Services are platform prerequisites, not bundled downloads. Use appropriately licensed installation media.

## Required changes and build workarounds

| File/component | Change made for the Alpha build |
|---|---|
| MMK | Link the Alpha executable from the kit; define MMK as a foreign command. |
| zlib | Manually compile the complete 12-module library instead of accepting the incomplete MMK output; test the supplied example. |
| JPEG | Manually compile all 46 library modules; populate LIBJPEG.OPT with JPEG:LIBJPEG.OLB/LIBRARY; link and run a separate test. |
| CONFIGURE.COM | Relax the original minimum OpenVMS V8.2 check for Alpha V7.3-1. Retain platform checks; VAX is not validated. Correct RMS/text record formatting when transferring DCL procedures. |
| Account quota | PGFLQUOTA increased from 50000 to 200000 pagelets; new login required. |
| X11 logical | DEFINE/PROCESS X11 DECW$INCLUDE; avoid Rosegarden header path conflicts. |
| RFB/RFBCONFIG.H | Undefine LIBVNCSERVER_HAVE_XKEYBOARD because XKBLIB.H is missing; preserve XTEST and XTestGrabControl. |
| Generated DESCRIP.MMS / CFLAGS | Use /NOOPTIMIZE/NODEBUG to reduce memory consumption; preserve original case-specific mappings; X11VNC build suppressed EMPTYFILE and UNINIT1 warnings. |
| OPT.OPT | Add ZLIB:LIBZ.OLB/LIBRARY to the final link options. |
| REMOTE.OBJ and V4L.OBJ | Recover incomplete/problematic objects by recompiling before linking. |
| LIBVNCSERVER/VMS_NONBLOCK.H | Add native decc$get_sdc and SYS$QIOW helper; generic fcntl and ioctl attempts did not solve the connection failure. |
| LIBVNCSERVER/SOCKETS.C | Include VMS_NONBLOCK.H; replace all three fcntl(sock or inetdSock, F_SETFL, O_NONBLOCK) calls with vms_nonblock using the same descriptor. |
| LIBVNCSERVER/RFBSERVER.C | Include VMS_NONBLOCK.H and replace the additional fcntl(sock, F_SETFL, O_NONBLOCK) call in client initialization. Verify the actual call, not merely the changed error label. |
| MMK dependency tracking | Use MMK/FORCE for changed header consumers, LIBRARY/REPLACE for both objects, then MMK/FORCE X11VNC.EXE. |

### Socket patch checklist

From LIBVNCSERVER, the EDT substitutions are:

```text
SUBSTITUTE|fcntl(sock, F_SETFL, O_NONBLOCK)|vms_nonblock(sock)|WHOLE
SUBSTITUTE|fcntl(rfbScreen->inetdSock, F_SETFL, O_NONBLOCK)|vms_nonblock(rfbScreen->inetdSock)|WHOLE
```

In SOCKETS.C expect two and one substitutions respectively. In RFBSERVER.C apply only the first substitution and expect one. Include the compatibility header at the beginning of both files using EDT INSERT 1;#include "VMS_NONBLOCK.H". Inspect each source before building.

The exact native helper used during the successful session is documented in [SOCKET-COMPATIBILITY.md](SOCKET-COMPATIBILITY.md), including instrumentation and its limitations. The earlier failed generic ioctl helper is retained for historical comparison. The optional HTTP server still contains non-blocking fcntl calls; do not enable it without addressing them. Other fcntl operations in CLEANUP.C and UNIXPW.C have different semantics.

### Rebuild commands

From LIBVNCSERVER, using the dependency logical names already configured:

```dcl
MMK/FORCE/MACRO=("CFLAGS=/INCLUDE=([],[-],ZLIB,JPEG)/FLOAT=IEEE/IEEE=DENORM/DEFINE=(HAVE_CONFIG_H)/NOOPTIMIZE/NODEBUG") SOCKETS.OBJ
MMK/FORCE/MACRO=("CFLAGS=/INCLUDE=([],[-],ZLIB,JPEG)/FLOAT=IEEE/IEEE=DENORM/DEFINE=(HAVE_CONFIG_H)/NOOPTIMIZE/NODEBUG") RFBSERVER.OBJ
LIBRARY/REPLACE VNCSERVER.OLB SOCKETS.OBJ
LIBRARY/REPLACE VNCSERVER.OLB RFBSERVER.OBJ
SET DEFAULT [-.X11VNC]
MMK/FORCE X11VNC.EXE
```

See [BUILD-ALPHA.md](BUILD-ALPHA.md) for the dependency and configuration history. Keyboard troubleshooting is in the socket journal; the exact final invocation and diagnostic patch application are not recorded, so neither is asserted as a required production change.

## Reproducibility limitations

This is a documented working Alpha session, not yet an unattended build kit. Exact local source revisions, modified configuration procedures, generated makefiles, dependency archive checksums and executable have not yet been imported. Preserve upstream notices and licensing when packaging sources. VAX support, independent QIO ABI tests, remote screen unlock and reconnect stability remain pending.

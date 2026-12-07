# OpenVMS Alpha build journal

7 December 2026 — DEC AlphaStation 255, OpenVMS V7.3-1.

This is a reconstruction of the successful interactive build, not a tested unattended installer. Exact original archives, modified CONFIGURE procedures and complete makefiles have not yet been imported. Commands use the development account's paths as examples. Keep DCL commands on individual lines.

## 1. Source layout and prerequisites

The original x11vnc 0.9.4 OpenVMS source archive was extracted to:

```text
DKA0:[ROYED.X11VNC.X11VNC-0_9_4]
    LIBVNCCLIENT.DIR
    LIBVNCSERVER.DIR
    X11VNC.DIR
    RFB.DIR
```

The original README.VMS describes @CONFIGURE, @BUILD and @X11VNC$STARTUP, followed by X11VNC -storepasswd and @START$VNCSERVER. It also describes view-only/no-password modes and @STOP$VNCSERVER. The manual build interrupted the original BUILD sequence, so generated startup procedures must not be assumed present.

## 2. MMK

MMK 3.9-9 was linked from its archive and defined as a foreign command:

```dcl
MMK :== $DKA0:[ROYED.MMK]MMK.EXE
```

## 3. zlib 1.2.3

The first MMK build only produced ADLER32. The complete set of 12 library modules was compiled manually and inserted into LIBZ.OLB. The supplied example executable passed its functional tests. The library directory logical is:

```dcl
DEFINE ZLIB DKA0:[ROYED.ZLIB.LIBSRC.ZLIB-1_2_3]
LIBRARY/LIST ZLIB:LIBZ.OLB
```

Check that all expected modules are present; a successful partial make is insufficient.

## 4. IJG JPEG 6b

Manually rebuilt all 46 library modules, using uppercase module names on VMS. LIBJPEG.OLB was listed successfully with 46 modules. A separate JPEGTEST.EXE linked and ran. The JPEG linker options file initially existed but was empty; it was recreated as follows:

```dcl
DEFINE JPEG DKA0:[ROYED.JPEG.JPEG-6B]
OPEN/WRITE OUT JPEG:LIBJPEG.OPT
WRITE OUT "JPEG:LIBJPEG.OLB/LIBRARY"
CLOSE OUT
LIBRARY/LIST JPEG:LIBJPEG.OLB
```

## 5. Configure x11vnc for older Alpha OpenVMS

The original CONFIGURE.COM rejects VAX and versions earlier than V8.2. Its Alpha version gate was relaxed for the V7.3-1 experiment. Intermediate procedures were named CONFIGURE_ALPHA.COM and CONFIGURE_ALPHA2_CRLF.COM. FTP/RMS text-record formatting needed correction before DCL would execute the procedure.

The modified configure successfully detected zlib, JPEG and X11, and generated RFBCONFIG.H, DESCRIP.MMS files and OPT.OPT. It reported snprintf/vsnprintf unavailable; these probes and any compatibility implications remain to be reviewed. Do not interpret relaxed version checking as proof of compatibility.

An existing LOGIN.COM defined X11 for another application (Rosegarden), so the build required:

```dcl
DEFINE/PROCESS X11 DECW$INCLUDE
```

LOGIN.COM was also corrected locally.

## 6. Compiler memory limits

RFBPROTO.C initially failed due to insufficient virtual memory. The account PGFLQUOTA was increased from 50000 to 200000 pagelets using AUTHORIZE under an appropriately privileged account. A new Telnet login showed approximately 195184 pagelets available. Record original quotas before adjusting them; choose values appropriate to system resources.

Compile with /NOOPTIMIZE/NODEBUG to reduce memory pressure. In the library directories the following flags were used:

```dcl
MMK/MACRO=("CFLAGS=/INCLUDE=([],[-],ZLIB,JPEG)/FLOAT=IEEE/IEEE=DENORM/DEFINE=(HAVE_CONFIG_H)/NOOPTIMIZE/NODEBUG")
```

The makefile's .FIRST target defines RFB; for manual compilation use:

```dcl
DEFINE RFB [-.RFB]
```

LibVNCClient completed with six modules, LibVNCServer with 32. Inspect the generated OLB files with LIBRARY/LIST.

## 7. DECwindows compatibility

The older DECwindows headers did not provide XKBLIB.H. In RFB:RFBCONFIG.H, change the definition of LIBVNCSERVER_HAVE_XKEYBOARD to an undef. XTEST remained enabled; remote input has not yet been validated.

In the X11VNC directory, DESCRIP.MMS was edited to disable optimization and debugging and suppress EMPTYFILE and UNINIT1 warnings for the build. Preserve the original compiler case/name mappings and all other configuration flags. V4L.C is not a usable video capture backend on this platform; its compile warning was encountered during this process.

## 8. Final linker recovery

Initial linking reported 17 unresolved symbols. REMOTE.OBJ was an incomplete/empty object left after a failed compilation. Remove only the invalid current object after checking its versions and rebuild:

```dcl
MMK REMOTE.OBJ
```

The top-level OPT.OPT also needed the zlib library entry. From the X11VNC subdirectory, if not already present:

```dcl
OPEN/APPEND OPTFILE [-]OPT.OPT
WRITE OPTFILE "ZLIB:LIBZ.OLB/LIBRARY"
CLOSE OPTFILE
```

V4L.OBJ was subsequently removed and rebuilt with MMK V4L.OBJ. The final MMK linked X11VNC.EXE without reported unresolved symbols or linker warnings.

## 9. First execution

```dcl
X11VNC :== $DKA0:[ROYED.X11VNC.X11VNC-0_9_4.X11VNC]X11VNC.EXE
X11VNC -version
X11VNC -storepasswd
SET DISPLAY/CREATE/TRANSPORT=LOCAL/NODE=0/SERVER=0/SCREEN=0
X11VNC -usepw -noshm -forever -rfbport 5900
```

Version output: x11vnc: 0.9.4 lastmod: 2007-10-04.

Password creation succeeded. The server initialized the local X11 framebuffer and reported PORT=5900. Earlier XDPYINFO attempts using a WSA display failed, but the later x11vnc startup did initialize the framebuffer. The Windows viewer connection failed in non-blocking socket setup.

See [socket compatibility investigation](SOCKET-COMPATIBILITY.md) for the current blocker, patch history and next tests.

## 10. Lessons from the interactive build

- Transfer VMS command procedures with appropriate RMS text records and line endings.
- Prefer short single-line DCL commands and OPEN/WRITE for small source files instead of multiline EDT pastes.
- COPY FILE.C;2 FILE.C;0 creates a new version; an unspecified output version can retain the source version and collide.
- Header edits may not be tracked by old generated makefiles. Force recompilation of affected objects when necessary.
- Updating an OLB did not automatically trigger the final link in this build. Rename the current executable to a backup before running MMK to force the link.
- Preserve the original archives, source revisions and copyright notices when preparing the eventual source distribution.

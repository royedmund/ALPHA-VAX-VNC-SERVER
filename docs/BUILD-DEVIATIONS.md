# Build deviations from the original OpenVMS kit

Target: DEC AlphaStation 255, OpenVMS Alpha V7.3-1, DECwindows Motif V1.2-6, TCP/IP Services V5.3-18. First successful remote desktop session: 7 December 2026.

This is the recorded interactive build path, not an unattended installer. See [download and patch checklist](DOWNLOADS-AND-PATCHES.md), [build journal](BUILD-ALPHA.md), and [socket investigation](SOCKET-COMPATIBILITY.md).

## 1. Original workflow versus the successful build

The original README.VMS workflow was @CONFIGURE, @BUILD, @X11VNC$STARTUP, X11VNC -storepasswd, and @START$VNCSERVER. The kit also supplies @STOP$VNCSERVER. Original START$VNCSERVER.COM was inspected: by default it uses SPAWN/NOWAIT/OUT=X11VNC.LOG/PROC=X11VNC X11VNC -many -usepw, with optional VIEWONLY and NOPASSWORD variants.

Our build instead used manual dependency builds, modified configuration, staged MMK builds, explicit linking, runtime compatibility patches and a foreground launch. The original generated startup procedures were not validated. Do not use the no-password mode.

## 2. Build dependencies before CONFIGURE

### MMK 3.9-9

Link the Alpha executable from the kit and define the foreign command:
```dcl
MMK :== $DKA0:[ROYED.MMK]MMK.EXE
```

### zlib 1.2.3

The initial make produced only ADLER32. We manually compiled the full 12-module library, inserted the objects into LIBZ.OLB and ran the supplied example successfully. Check LIBRARY/LIST LIBZ.OLB rather than trusting make completion.
```dcl
DEFINE ZLIB DKA0:[ROYED.ZLIB.LIBSRC.ZLIB-1_2_3]
LIBRARY/LIST ZLIB:LIBZ.OLB
```

### JPEG 6b

Manually rebuild all 46 modules and verify LIBJPEG.OLB. A separate JPEGTEST.EXE linked and ran. The empty linker option file had to be populated:
```dcl
DEFINE JPEG DKA0:[ROYED.JPEG.JPEG-6B]
OPEN/WRITE OUT JPEG:LIBJPEG.OPT
WRITE OUT "JPEG:LIBJPEG.OLB/LIBRARY"
CLOSE OUT
LIBRARY/LIST JPEG:LIBJPEG.OLB
```

Exact dependency module-by-module CC command lists are not fully captured here; use the matching kits and verify the counts.

## 3. CONFIGURE.COM changes — verified against the original and patched files

The actual uploaded CONFIGURE.COM and CONFIGURE_ALPHA2_CRLF.COM were compared. The following differences were found:

- Original architecture gate: `$IF (CPU.EQS."VAX").OR.(OS.LES."V8.2")`. Patched gate:
```dcl
$IF (CPU.EQS."VAX").OR.((OS.LES."V8.2").AND.((CPU.NES."Alpha").OR.(F$EDIT(OS,"TRIM").NES."V7.3-1")))
```
- This allows the specific Alpha V7.3-1 target; VAX remains rejected.
- Add explicit zlib diagnostic messages when compiler or linker probes fail.
- JPEG probe: restore visible output/error reporting, print the compile/link status using F$FAO("!8XL",TMP), and use `$IF (.NOT. TMP)` instead of requiring a single hard-coded success status. Restore SYS$ERROR redirection after the JPEG test.
- Correct the generated HAVE_SNPRINTF condition to test HAVE_SNPRINTF, not HAVE_VSNPRINTF.
- Guard final cleanup with `$IF F$SEARCH("TEST.*;*") .NES. "" THEN DELETE TEST.*;*`.
- Transfer the command procedure with VMS-compatible text records; the CRLF version resolved the transfer-format issue.

From the source root:
```dcl
DEFINE/PROCESS X11 DECW$INCLUDE
@CONFIGURE_ALPHA2_CRLF
```
The X11 logical was previously pointed at Rosegarden headers. Configure found zlib, JPEG and X11 and generated the makefiles and RFBCONFIG.H. snprintf/vsnprintf probes reported unavailable; review before generalizing the port.

## 4. Replace the original @BUILD with staged compilation

RFBPROTO.C exhausted virtual memory. PGFLQUOTA was raised from 50000 to 200000 pagelets using AUTHORIZE, and a new login was required. Adjust account quotas only with appropriate authority and system resource checks.

Build the libraries individually, using the recorded compiler flags:
```dcl
SET DEFAULT DKA0:[ROYED.X11VNC.X11VNC-0_9_4.LIBVNCCLIENT]
MMK/MACRO=("CFLAGS=/INCLUDE=([],[-],ZLIB,JPEG)/FLOAT=IEEE/IEEE=DENORM/DEFINE=(HAVE_CONFIG_H)/NOOPTIMIZE/NODEBUG")
LIBRARY/LIST VNCVIEWER.OLB
SET DEFAULT [-.LIBVNCSERVER]
MMK/MACRO=("CFLAGS=/INCLUDE=([],[-],ZLIB,JPEG)/FLOAT=IEEE/IEEE=DENORM/DEFINE=(HAVE_CONFIG_H)/NOOPTIMIZE/NODEBUG")
LIBRARY/LIST VNCSERVER.OLB
```
Expected module counts: six and 32 respectively. MMK .FIRST defines RFB [-.RFB]; define it manually for direct CC commands.

## 5. Repair the generated executable build

- In RFB/RFBCONFIG.H undefine LIBVNCSERVER_HAVE_XKEYBOARD because XKBLIB.H is unavailable. Preserve XTEST and XTestGrabControl.
- Edit X11VNC/DESCRIP.MMS to use /NOOPTIMIZE/NODEBUG while retaining original include paths and case-specific symbol mappings. The interactive build used /WARN=DIS=(EMPTYFILE,UNINIT1) for encountered warnings.
- Run MMK in X11VNC. The initial link had 17 unresolved symbols; REMOTE.OBJ was incomplete after compilation failure. Remove only invalid versions and rebuild REMOTE.OBJ; V4L.OBJ was also rebuilt.
- The generated root OPT.OPT lacked the zlib library reference. From X11VNC, inspect it and append only if absent:
```dcl
OPEN/APPEND OPTFILE [-]OPT.OPT
WRITE OPTFILE "ZLIB:LIBZ.OLB/LIBRARY"
CLOSE OPTFILE
MMK/FORCE X11VNC.EXE
```
Final link uses [-.LIBVNCCLIENT]VNCVIEWER/LIB, [-.LIBVNCSERVER]VNCSERVER/LIB, JPEG:LIBJPEG/OPT and [-]OPT/OPT. The first native executable linked without reported errors.

## 6. Launch directly instead of using the original daemon script

```dcl
X11VNC :== $DKA0:[ROYED.X11VNC.X11VNC-0_9_4.X11VNC]X11VNC.EXE
X11VNC -version
X11VNC -storepasswd
SET DISPLAY/CREATE/TRANSPORT=LOCAL/NODE=0/SERVER=0/SCREEN=0
X11VNC -usepw -noshm -forever -rfbport 5900
```
LOCAL transport shares the physical screen. The initial launch captured the framebuffer and listened on port 5900 but failed to accept an RFB session because fcntl non-blocking setup was not implemented.

## 7. Native socket compatibility and incremental rebuild

Generic ioctl(FIONBIO) was tried but did not complete a session. The successful approach used the native QIO candidate recorded in [SOCKET-COMPATIBILITY.md](SOCKET-COMPATIBILITY.md). Add VMS_NONBLOCK.H to SOCKETS.C and RFBSERVER.C; replace all three original calls in SOCKETS.C and one in RFBSERVER.C. Verify the actual function calls, not merely error message labels.

```dcl
SET DEFAULT DKA0:[ROYED.X11VNC.X11VNC-0_9_4.LIBVNCSERVER]
SEARCH SOCKETS.C,RFBSERVER.C "fcntl","vms_nonblock"
MMK/FORCE/MACRO=("CFLAGS=/INCLUDE=([],[-],ZLIB,JPEG)/FLOAT=IEEE/IEEE=DENORM/DEFINE=(HAVE_CONFIG_H)/NOOPTIMIZE/NODEBUG") SOCKETS.OBJ
MMK/FORCE/MACRO=("CFLAGS=/INCLUDE=([],[-],ZLIB,JPEG)/FLOAT=IEEE/IEEE=DENORM/DEFINE=(HAVE_CONFIG_H)/NOOPTIMIZE/NODEBUG") RFBSERVER.OBJ
LIBRARY/REPLACE VNCSERVER.OLB SOCKETS.OBJ
LIBRARY/REPLACE VNCSERVER.OLB RFBSERVER.OBJ
SET DEFAULT [-.X11VNC]
MMK/FORCE X11VNC.EXE
```
Ordinary MMK missed changed header dependencies and sometimes did not relink after library replacement. /FORCE was verified. Earlier executable renames left older versions; use explicit forced relinking and inspect the newest version.

Do not blindly replace unrelated descriptor flag or duplication calls. Optional HTTPD socket paths remain unvalidated.

## 8. Verification

RFB 3.8, VNC password authentication, remote framebuffer, XTEST pointer movement and basic DECterm keyboard input were demonstrated. TightVNC initially used Raw encoding on the trusted LAN. Do not enter passwords while keyboard debugging is enabled. The exact final keyboard test command and application of the diagnostic patch were not captured; no permanent new keyboard driver was shown to be necessary.

Screen unlocking, special keys, reconnects, long-running stability, independent QIO ABI/non-blocking semantics and VAX compatibility remain to be validated. Full patched source kits and generated makefiles are not yet packaged. Preserve all local working source versions and binaries before further changes.

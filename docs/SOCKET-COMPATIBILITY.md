# Non-blocking socket compatibility investigation

## Observations on 7 December 2026

Original server startup reported:

```text
The VNC desktop is: alpha1.mshome.net:0
PORT=5900
```

TightVNC Viewer attempted to connect, but the server reported:

```text
rfbCheckFds: fcntl: function not implemented
```

The three non-blocking calls in LIBVNCSERVER/SOCKETS.C use fcntl with F_SETFL and O_NONBLOCK. The first patch replaced all three with a compatibility helper. It compiled and linked, but did not complete the connection.

## First patch: ioctl (compiled, runtime failure persists)

From the LIBVNCSERVER directory:

```dcl
COPY SOCKETS.C SOCKETS_ORIGINAL.C
EDIT/EDT/COMMAND=NL: SOCKETS.C
```

At the EDT command prompt:

```text
SUBSTITUTE|fcntl(sock, F_SETFL, O_NONBLOCK)|vms_nonblock(sock)|WHOLE
SUBSTITUTE|fcntl(rfbScreen->inetdSock, F_SETFL, O_NONBLOCK)|vms_nonblock(rfbScreen->inetdSock)|WHOLE
EXIT
```

Two substitutions and one substitution respectively. An attempted multiline insertion corrupted the file; recovery used COPY SOCKETS.C;2 SOCKETS.C;0. Version 4 was the recovered file; version 5 added the header at the beginning using EDT:

```text
INSERT 1;#include "VMS_NONBLOCK.H"
EXIT
```

The original helper was created with DCL:

```dcl
OPEN/WRITE OUT VMS_NONBLOCK.H
WRITE OUT "#include <ioctl.h>"
WRITE OUT "static int vms_nonblock(int sock)"
WRITE OUT "{ int enabled = 1; return ioctl(sock, FIONBIO, &enabled); }"
CLOSE OUT
```

SEARCH SOCKETS.C "VMS_NONBLOCK" confirmed the include and three call sites. The source compiled without diagnostics.

```dcl
MMK/MACRO=("CFLAGS=/INCLUDE=([],[-],ZLIB,JPEG)/FLOAT=IEEE/IEEE=DENORM/DEFINE=(HAVE_CONFIG_H)/NOOPTIMIZE/NODEBUG") SOCKETS.OBJ
LIBRARY/REPLACE VNCSERVER.OLB SOCKETS.OBJ
SET DEFAULT [-.X11VNC]
RENAME X11VNC.EXE X11VNC_OLD.EXE
MMK
```

The rename was necessary because MMK did not relink automatically when the library changed. The forced link completed without warnings.

On retry, the server logged an incoming client connection followed by:

```text
fcntl failed: function not implemented
```

The original diagnostic labels still say fcntl even though the calls have been replaced. SEARCH across the active LibVNCServer C files showed all three replacements; original calls remain only in the backup source. This suggests the ioctl path also fails, but the exact failing operation still needs instrumentation. Do not bypass non-blocking setup by falsely returning success.

## Native TCP/IP investigation

The C runtime header library contains:

```c
int decc$get_sdc(int __descrip_no);
```

Searching a binary TLB produced control characters; use LIBRARY/EXTRACT on the appropriate header module instead when needed.

Attempting to extract TCPIP$INETDEF from SYS$STARLET_C.TLB failed with LBR-E-KEYNOTFND. The header was found as a standalone file:

```dcl
DIRECTORY SYS$LIBRARY:TCPIP*.*H
DIRECTORY SYS$COMMON:[SYSLIB]TCPIP*.*TLB
SEARCH SYS$LIBRARY:TCPIP$INETDEF.H "IOCTL","FIONBIO","item_list","ioctl_comm"
```

Observed files: TCPIP$INETDEF.H, TCPIP$RPCXDR.H, TCPIP$TEMPLATES.TLB.

Observed definitions:

```c
#define INET$C_IOCTL 2
#define TCPIP$C_IOCTL 2
#define FIONBIO -2147195266
```

## Second patch: native QIO candidate (NOT TESTED)

The following is the experimental helper proposed immediately before the repository was created. It is preserved as a historical candidate, not as a validated implementation. In particular, the IOCTL request layout, item-list format, pointer sizes/alignment, P5 argument convention and interaction with the C runtime need verification against the TCP/IP V5.3 programming manual and a minimal socket test before relying on it. No compiler or runtime results have been reported for this candidate.

```c
#include <stdio.h>
#include <errno.h>
#include <starlet.h>
#include <iodef.h>
#include <tcpip$inetdef.h>
extern int decc$get_sdc(int);

static int vms_nonblock(int sock)
{
    int enabled = 1;
    int chan = decc$get_sdc(sock);
    unsigned int status;
    unsigned short iosb[4] = {0};
    struct { unsigned int cmd; void *addr; } req;
    struct { unsigned short len, type; void *addr; } item;
    if (chan < 0) return -1;
    req.cmd = FIONBIO;
    req.addr = &enabled;
    item.len = sizeof(req);
    item.type = TCPIP$C_IOCTL;
    item.addr = &req;
    status = sys$qiow(0,chan,IO$_SETMODE,iosb,0,0,0,0,0,0,&item,0);
    if (!(status & 1) || !(iosb[0] & 1)) {
        printf("FIONBIO: QIO=%08X IOSB=%04X\n",status,iosb[0]);
        errno = EIO;
        return -1;
    }
    return 0;
}
```

Use DCL OPEN/WRITE and one WRITE per source line if transferring this candidate for controlled testing. Force a rebuild of SOCKETS.OBJ if the makefile does not notice the changed header; inspect object timestamps. Do not assume MMK/FORCE availability without checking local MMK help. Replace the library module and force a fresh executable link as above.

## Next validation steps

1. Verify documented native QIO argument ABI on TCP/IP V5.3, including actual channel value and status semantics.
2. Test non-blocking setup independently on listening and accepted sockets; log QIO status and IOSB status.
3. Verify that C runtime recv/read on a socket with no data returns promptly with the correct would-block indication.
4. Update misleading fcntl error labels and retry x11vnc in foreground.
5. Verify RFB negotiation, authentication, framebuffer updates, input and reconnect.
6. Consider pixel caching (-ncache) only after basic functionality is stable.

Keep the last known compiled executable and original source versions available for rollback. This remains an Alpha-only experiment; VAX support has not been demonstrated.


## Evening development update — 7 December 2026, 20:01

The native QIO candidate compiled without reported errors or warnings. MMK did not notice the changed header automatically; /FORCE was verified to work. The executable X11VNC.EXE;3 contained the FIONBIO diagnostic string, and VNCSERVER.OLB;2 contained all 32 modules. Subsequent forced links also succeeded.

Add instrumentation to VMS_NONBLOCK.H immediately before the channel validity check (EDT line 15 in the original candidate):
```text
INSERT 15;fprintf(stderr,"VMS_NONBLOCK: sock=%d chan=%d errno=%d\n",sock,chan,errno);
EXIT
```

Observed socket descriptor 4, native channel 512 (0x0200), errno 2 on first connection and 81 on subsequent attempts. No QIO failure diagnostic appeared. The first helper apparently returns successfully; actual non-blocking semantics remain unverified. Errno may be stale.

Display startup confirmed LOCAL _WSA7:, indexed 8-bit PseudoColor, framebuffer depth/bpp/stride 8/8/1920, read rate approximately 1 MB/sec, XTEST available, RECORD/FBPM/DPMS unavailable and Xinerama library unavailable. TCP port 5900 listens and incoming connections arrive. Raw TightVNC encoding did not resolve the socket failure.

### Additional client initialization call

A full source search identified another fcntl(sock, F_SETFL, O_NONBLOCK) in RFBSERVER.C, in client initialization. HTTPD.C contains two additional non-blocking sequences, deferred because HTTP service is not required. CLEANUP.C and UNIXPW.C contain different descriptor operations and must not be blindly replaced.

An attempted RFBSERVER patch added the header and changed the log label but **did not replace the actual fcntl call**. The latest source search proved this:
```c
#include "VMS_NONBLOCK.H"
      if (fcntl(sock, F_SETFL, O_NONBLOCK) < 0) {
        rfbLogPerror("rfbNewClient: vms_nonblock failed");
```

This explains the observed log: one VMS_NONBLOCK diagnostic followed by the incoming connection and rfbNewClient failure. RFBSERVER.OBJ contained the QIO diagnostic, and the final executable contained two records matching VMS_NONBLOCK, but string presence does not prove that the helper is called.

### Next corrective step (pending test)

From LIBVNCSERVER, edit RFBSERVER.C:
```text
SUBSTITUTE|fcntl(sock, F_SETFL, O_NONBLOCK)|vms_nonblock(sock)|WHOLE
EXIT
```
Require one substitution and inspect the actual source before compiling. Then:
```dcl
MMK/FORCE/MACRO=("CFLAGS=/INCLUDE=([],[-],ZLIB,JPEG)/FLOAT=IEEE/IEEE=DENORM/DEFINE=(HAVE_CONFIG_H)/NOOPTIMIZE/NODEBUG") RFBSERVER.OBJ
LIBRARY/REPLACE VNCSERVER.OLB RFBSERVER.OBJ
SET DEFAULT [-.X11VNC]
MMK/FORCE X11VNC.EXE
SET DISPLAY/CREATE/TRANSPORT=LOCAL/NODE=0/SERVER=0/SCREEN=0
X11VNC -usepw -noshm -forever -rfbport 5900
```

Expect two helper invocations per accepted client if both call sites execute. Verify authentication and desktop access before declaring success. Native QIO ABI and C runtime non-blocking behaviour remain to be independently tested. No successful VNC session has yet been demonstrated.


## Successful Alpha session — 7 December 2026, 20:05

After correcting the remaining RFBSERVER.C call, both invocations of the native helper appeared in the runtime log:

```text
VMS_NONBLOCK: sock=4 chan=512 errno=2
Got connection from client
VMS_NONBLOCK: sock=4 chan=512 errno=2
Client Protocol Version 3.8
Protocol version sent 3.8, using 3.8
rfbProcessClientSecurityType: executing handler for type 2
Using raw encoding for client
```

VNC password authentication completed and TightVNC displayed the actual Compaq DECwindows lock screen. The server reported 834.2 KB/sec effective network rate, 2.0 ms latency and approximately 1 MB/sec framebuffer read speed. These are observations from one session, not a benchmark. Native QIO works sufficiently for the demonstrated RFB session; independent ABI and non-blocking tests remain desirable.

## Remote input investigation and successful DECterm demonstration

Initially the operator could not enter the DECwindows unlock password remotely. TightVNC view-only was unchecked. Mouse debugging demonstrated XTestFakeMotionEvent followed by XQueryPointer returning matching coordinates. Keyboard debugging initially produced no keyboard callbacks. Source inspection confirmed screen->kbdAddEvent = keyboard, the TCP rfbKeyEvent handler with its !cl->viewOnly permission check, and XTEST enabled with XKB disabled.

The diagnostic test procedure proposed adding a message at each rfbKeyEvent case in RFBSERVER.C, preserving the existing permission check:

```text
SUBSTITUTE|case rfbKeyEvent:|case rfbKeyEvent: rfbLog("RFB KEY EVENT: viewOnly=%d\n",cl->viewOnly);|WHOLE
```

Verify substitutions, rebuild RFBSERVER.OBJ with MMK/FORCE, replace the library module and force relinking. The diagnostic startup command proposed was:

```dcl
X11VNC -usepw -noshm -forever -rfbport 5900 -noxkb -input KMB -debug_keyboard
```

Never enter actual passwords with keyboard debugging enabled. The diagnostic patch and options were proposed; the exact final invocation and patch application were not independently captured.

The subsequent operator screenshots show the same unlocked CDE desktop on the physical AlphaStation monitor and Windows TightVNC Viewer, including the DECterm test text:

```text
$ test keyboard 12345 qwerty
```

This establishes the first functional remote desktop and basic keyboard demonstration. The exact cause of the earlier missing keyboard events is not yet proven, and remote unlocking itself, mouse buttons, modifiers, reconnects and extended stability remain to be explicitly validated. Preserve the working local executable and source versions before further changes. No VAX build has been attempted.

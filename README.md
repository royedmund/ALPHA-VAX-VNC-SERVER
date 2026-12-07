# ALPHA-VAX-VNC-SERVER

Native VNC desktop sharing for vintage DEC Alpha and, eventually, VAX systems running OpenVMS and DECwindows.

## Objective

Share the actual physical DECwindows desktop with a modern VNC viewer, rather than merely redirecting individual X11 applications to a Windows X server. This project builds on Alexey Chupahin's OpenVMS port of x11vnc 0.9.4 (last modified 2007-10-04), obtained from the [VAX/VMS archive](https://vaxvms.org/). Credit belongs to the original x11vnc and LibVNCServer developers and the OpenVMS port author.

## Status — 7 December 2026

**First functional Alpha development milestone — 7 December 2026.**

Native VNC authentication, physical DECwindows desktop sharing and basic remote input have now been demonstrated on the AlphaStation. The proposed milestone name is v0.1.0-alpha; no formal release or binary distribution has been created.

| Milestone | Result |
|---|---|
| MMK 3.9-9 | Built |
| zlib 1.2.3 | Built; example tests passed |
| IJG JPEG 6b | 46 modules; independent link/run test passed |
| LibVNCClient | 6 modules built |
| LibVNCServer | 32 modules built |
| x11vnc 0.9.4 | Compiled and linked natively on Alpha |
| Password creation | Passed |
| Local X11 framebuffer initialization | Passed in server startup |
| TCP port 5900 | Listening |
| Incoming Windows client | Connection received |
| Non-blocking socket setup | Native QIO helper used at both client initialization stages; successful session observed |
| RFB 3.8 and VNC authentication | Passed |
| Physical desktop updates | Demonstrated |
| Remote mouse movement | XTEST confirmed |
| Basic keyboard input | DECterm test demonstrated |
| Remote screen unlock and reconnect | Further validation required |
| VAX | Future target; not built or tested |

## Working remote desktop — 7 December 2026

![TightVNC Viewer on Windows 11 displaying the native OpenVMS Alpha DECwindows CDE desktop with two DECterm windows and a keyboard test](images/alpha-vnc-desktop.webp)

*Actual screenshot from the successful AlphaStation session, showing the physical DECwindows desktop in TightVNC Viewer and the DECterm keyboard test. Resized for the README.*

## Development platform

- DEC AlphaStation 255, 233 MHz
- OpenVMS Alpha V7.3-1
- DECwindows Motif V1.2-6, CDE desktop
- Compaq TCP/IP Services V5.3-18
- Native C compiler, DCL, EDT and MMK
- Windows 11 development workstation with PuTTY, Xming and TightVNC Viewer

## Architecture

```mermaid
flowchart LR
    A[Physical DECwindows desktop] <-->|X11 LOCAL transport| B[x11vnc 0.9.4]
    B --> C[LibVNCServer]
    Z[zlib 1.2.3] --> C
    J[JPEG 6b] --> C
    C <-->|RFB over TCP 5900| D[Windows TightVNC Viewer]
    D -. keyboard and mouse via XTEST .-> B
```

Xming remains useful for separately displayed applications. The VNC server does not require inbound TCP port 6000 on the Alpha when using LOCAL X11 transport.

## Software downloads

The historical packages used for this build are:

- [X11VNC 0.9.4 OpenVMS source ZIP](https://vaxvms.org/X11VNC-0_9_4.ZIP)
- [MMK 3.9-9](https://www.digiater.nl/openvms/freeware/v70/mmk/mmk.zip)
- [zlib 1.2.3](https://www.digiater.nl/openvms/decus/vmslt06a/vu/zlib-1_2_3.zip)
- [JPEG 6b for OpenVMS](https://www.digiater.nl/openvms/decus/vmslt02a/vu/libjpeg-6b-vms.zip)
- [TightVNC Viewer](https://www.tightvnc.com/download.php) for Windows

LibVNCServer and LibVNCClient are included in the historical X11VNC source kit. See the [download and required modifications guide](docs/DOWNLOADS-AND-PATCHES.md) for provenance, archive availability caveats and the consolidated patch checklist. Original archives have not been re-downloaded or checksum-verified.

## Documentation

- [Software downloads and required modifications](docs/DOWNLOADS-AND-PATCHES.md)

- [Build deviations from the original OpenVMS instructions](docs/BUILD-DEVIATIONS.md)
- [Build and troubleshooting journal](docs/BUILD-ALPHA.md)
- [Socket compatibility investigation](docs/SOCKET-COMPATIBILITY.md)

## Running the current build

The following startup sequence established the first successful remote display session:

```dcl
X11VNC :== $DKA0:[ROYED.X11VNC.X11VNC-0_9_4.X11VNC]X11VNC.EXE
X11VNC -version
X11VNC -storepasswd
SET DISPLAY/CREATE/TRANSPORT=LOCAL/NODE=0/SERVER=0/SCREEN=0
X11VNC -usepw -noshm -forever -rfbport 5900
```

Adjust local paths and account names to suit your installation. Connect TightVNC Viewer to the Alpha's LAN IP followed by `::5900`. Both non-blocking socket setup calls now use the native QIO helper. The first successful VNC session was recorded at 20:05 on 7 December 2026, followed by a DECterm keyboard test. Use the diagnostic options in the socket compatibility journal only for troubleshooting, never when entering real passwords.

**Security:** this is legacy experimental software. Use only an isolated or trusted LAN, restrict access to the intended client, and do not expose port 5900 to the internet. Classic VNC password authentication does not encrypt the desktop session. Never commit password files.

## Roadmap

1. Preserve the successful source and executable; independently validate the native QIO ABI and non-blocking semantics.
2. Confirm remote screen unlocking, modifier keys, mouse buttons, reconnects and stability.
3. Remove temporary diagnostics and evaluate Tight encoding, colour fidelity and performance.
4. Package repeatable build and startup procedures.
5. Investigate VAX compatibility independently.

## Source and licensing

This repository initially contains documentation of the porting work, not the complete upstream source tree or executable. Preserve upstream copyright notices and applicable licenses when importing code. No new license for upstream code is asserted here.

References: [x11vnc project](https://github.com/LibVNC/x11vnc), [LibVNCServer](https://github.com/LibVNC/libvncserver), [zlib](https://zlib.net/), [Independent JPEG Group](https://www.ijg.org/).

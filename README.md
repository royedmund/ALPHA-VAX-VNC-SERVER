# ALPHA-VAX-VNC-SERVER

Native VNC desktop sharing for vintage DEC Alpha and, eventually, VAX systems running OpenVMS and DECwindows.

## Objective

Share the actual physical DECwindows desktop with a modern VNC viewer, rather than merely redirecting individual X11 applications to a Windows X server. This project builds on Alexey Chupahin's OpenVMS port of x11vnc 0.9.4 (last modified 2007-10-04), obtained from the [VAX/VMS archive](https://vaxvms.org/). Credit belongs to the original x11vnc and LibVNCServer developers and the OpenVMS port author.

## Status — 7 December 2026

**Development snapshot, not a working remote desktop release.**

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
| Non-blocking socket setup | Native QIO helper compiled; remaining RFBSERVER fcntl call identified |
| Authentication, desktop updates, keyboard/mouse | Not yet demonstrated |
| VAX | Future target; not built or tested |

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
    D -. keyboard and mouse, pending validation .-> B
```

Xming remains useful for separately displayed applications. The VNC server does not require inbound TCP port 6000 on the Alpha when using LOCAL X11 transport.

## Documentation

- [Build and troubleshooting journal](docs/BUILD-ALPHA.md)
- [Socket compatibility investigation](docs/SOCKET-COMPATIBILITY.md)

## Running the current build

The following is the tested startup sequence, not a claim that a complete VNC session works:

```dcl
X11VNC :== $DKA0:[ROYED.X11VNC.X11VNC-0_9_4.X11VNC]X11VNC.EXE
X11VNC -version
X11VNC -storepasswd
SET DISPLAY/CREATE/TRANSPORT=LOCAL/NODE=0/SERVER=0/SCREEN=0
X11VNC -usepw -noshm -forever -rfbport 5900
```

Adjust local paths and account names to suit your installation. Connect TightVNC Viewer to the Alpha's LAN IP followed by `::5900`. The current build accepts incoming TCP connections. The native QIO helper runs for the first socket operation without reporting failure, but RFBSERVER.C still contains an unpatched fcntl call despite an earlier attempted substitution. Correcting and testing that call is the immediate next step. Non-blocking behaviour, authentication and desktop access remain unverified. See the evening update in the socket compatibility journal.

**Security:** this is legacy experimental software. Use only an isolated or trusted LAN, restrict access to the intended client, and do not expose port 5900 to the internet. Classic VNC password authentication does not encrypt the desktop session. Never commit password files.

## Roadmap

1. Verify native TCP/IP non-blocking socket control and C runtime interoperability.
2. Complete RFB handshake and password authentication.
3. Verify framebuffer updates, keyboard and mouse, reconnects and stability.
4. Package repeatable build and startup procedures.
5. Investigate VAX compatibility independently.

## Source and licensing

This repository initially contains documentation of the porting work, not the complete upstream source tree or executable. Preserve upstream copyright notices and applicable licenses when importing code. No new license for upstream code is asserted here.

References: [x11vnc project](https://github.com/LibVNC/x11vnc), [LibVNCServer](https://github.com/LibVNC/libvncserver), [zlib](https://zlib.net/), [Independent JPEG Group](https://www.ijg.org/).

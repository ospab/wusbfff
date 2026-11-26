# wusbfff — WebUSB for Firefox

Firefox has no WebUSB. `wusbfff` adds the `navigator.usb` API with an extension, and a small native
helper (Python + pyusb + libusb) running on your computer does the actual USB work.

**Status:** version 0.2.0, early. Windows only. Not yet published on addons.mozilla.org, and no GitHub
release yet. Read [Known issues](#known-issues) before relying on it with a Meta Quest.

- [Requirements](#requirements)
- [Install (Windows)](#install-windows)
- [Installing the add-on](#installing-the-add-on)
- [Using it](#using-it)
- [Update and uninstall](#update-and-uninstall)
- [Troubleshooting](#troubleshooting)
- [Known issues](#known-issues)
- [API support](#api-support)
- [How it works](#how-it-works)
- [Security and privacy](#security-and-privacy)
- [Development](#development)
- [License](#license)

## Requirements

- Windows 10 or 11
- Firefox 140 or newer (desktop)
- Python 3 (the installer can install it through `winget`)
- A WinUSB-based driver for the device you want to use (see [Drivers](#drivers))

## Install (Windows)

The extension needs the native helper. One line in PowerShell installs it for the current user,
without administrator rights:

```powershell
irm https://raw.githubusercontent.com/ospab/wusbfff/main/get.ps1 | iex
```

This runs a script from this repository, so read [get.ps1](get.ps1) and [install.ps1](install.ps1)
first if you want to know what it does:

1. Downloads the latest GitHub release, or the `main` branch while there is no release.
2. Finds Python 3. If there is none, asks before installing Python 3.12 with `winget`.
3. Copies the helper to `%LOCALAPPDATA%\wusbfff`, creates a virtual environment there and installs
   the dependencies from [host/requirements.txt](host/requirements.txt).
4. Registers the helper for Firefox (`HKCU\Software\Mozilla\NativeMessagingHosts\wusbfff`).
5. Checks whether a connected Quest or Android device has a WinUSB driver. It does not install drivers.

Other ways to run the same installer:

- double-click [install.cmd](install.cmd), or the `install-wusbfff.cmd` offered by the extension popup;
- from a clone or an unzipped release: `powershell -ExecutionPolicy Bypass -File install.ps1`
  (the folder can be deleted afterwards).

## Installing the add-on

Right after installation the extension opens a setup page. The same view is in its toolbar popup: it says
whether the helper is reachable and, if not, lets you copy the install command, download the `.cmd`
installer or open this repository. An extension cannot run programs, so you start the installer yourself.

Until the add-on is listed on addons.mozilla.org (AMO), get it one of these ways. Release and Beta Firefox
only install **signed** add-ons.

| Way | Works in | Survives restart |
|---|---|---|
| Sign it yourself (free, private): `.\package.ps1 -Sign` | any Firefox | yes |
| Unsigned `.xpi` with `xpinstall.signatures.required` = `false` in `about:config` | Developer Edition, Nightly, unbranded builds, ESR | yes |
| `about:debugging#/runtime/this-firefox` → *Load Temporary Add-on* → `extension\manifest.json` | any Firefox | no |

For signing, create API keys at <https://addons.mozilla.org/developers/addon/api/key/> and keep them out of
the repository:

```powershell
$env:WEB_EXT_API_KEY = "user:..."; $env:WEB_EXT_API_SECRET = "..."
.\package.ps1 -Sign
```

AMO signs each version number only once, across both channels: a version signed this way cannot be
submitted again as a public listing.

The installer also leaves an add-on copy at `%LOCALAPPDATA%\wusbfff\wusbfff.xpi` (unsigned unless the
release ships a signed one).

## Using it

Open a site that uses WebUSB (it must be HTTPS, `http://localhost` or `http://127.0.0.1`) and press its
connect button. wusbfff shows its own device chooser listing the devices that match the site's filters, so
you only see what the site asked for. The choice is remembered for that site until the site calls
`device.forget()`.

### Status page

[docs/index.html](docs/index.html) checks the whole chain: secure context, `navigator.usb`, the extension,
the helper (with round-trip latency) and USB enumeration. It is written to be served by GitHub Pages at
`https://ospab.github.io/wusbfff/`, which **is not enabled yet**. Until then run it locally:

```powershell
py -3 -m http.server 8081 --directory docs
```

and open <http://localhost:8081>.

### Tester

```powershell
py -3 -m http.server 8080 --directory tester
```

Open <http://localhost:8080>. [tester/index.html](tester/index.html) is a single self-contained React page
(no internet needed): pick a device, open it, claim interfaces, run GET_DESCRIPTOR, or send an ADB `CNXN`
handshake. An `AUTH` reply means the path to the device works and it is asking you to accept the key.

## Update and uninstall

**Update the helper:** run the install command again, then restart Firefox.

**Uninstall:** close Firefox, run

```powershell
irm https://raw.githubusercontent.com/ospab/wusbfff/main/uninstall.ps1 | iex
```

(or `uninstall.ps1` from a clone), then remove the add-on in `about:addons`. This deletes the registry
entry and `%LOCALAPPDATA%\wusbfff`. Python is left installed.

## Troubleshooting

| What you see | What to do |
|---|---|
| Popup says **Native helper not found** | Run the installer, then press *Check again*. The *Technical details* section shows the exact error. |
| `navigator.usb` is missing on a page | The page must be HTTPS, `localhost` or `127.0.0.1`, and not inside a frame. Reload it after installing the add-on. |
| Chooser says **No compatible devices found** | The device does not match the site's filters, or Windows does not see it (check Device Manager). |
| `SecurityError: Access denied to the device` | Another program holds the device. Run `adb kill-server`, close Meta Quest Link, see [Known issues](#known-issues). |
| `NotSupportedError: No WinUSB/libusb driver…` | Install a WinUSB-based driver, see [Drivers](#drivers). |
| Quest does not appear in Windows at all | Not a driver problem: use a data cable, another port, accept the data prompt in the headset, enable developer mode. |
| Device shown as "Meta / Oculus device (ADB)" or "USB device" | The device name could not be read, usually because it is busy. |

### Drivers

libusb on Windows can only use devices (or interfaces) bound to a WinUSB-compatible driver.

- Meta Quest: [Meta ADB driver](https://developer.oculus.com/downloads/package/oculus-adb-drivers/)
  (also installed by Meta's PC software).
- Android: [Google USB driver](https://developer.android.com/studio/run/win-usb).
- Other devices: WinUSB can be assigned with [Zadig](https://zadig.akeo.ie/). This replaces the current
  driver, so programs relying on the old one stop seeing the device. Do not do this to mice, keyboards or disks.

## Known issues

- **Meta Quest and other composite devices can fail with `Access denied`.** libusb on Windows opens every
  interface of a composite device at once. If any of them is held by another program (Meta's
  *Oculus VR Runtime Service* `OVRService`, a running ADB server), opening fails even though the interface
  the site wants is free. Workaround: `adb kill-server`, close Meta Quest Link and, from an administrator
  PowerShell, `Stop-Service OVRService` (start it again with `Start-Service OVRService`). The workaround has
  not been confirmed on real hardware. The likely fix, talking to the single interface through WinUSB, is
  not implemented.
- No end-to-end test with real hardware has succeeded yet.
- A device without a readable serial number is identified by its USB position, so sites ask for permission
  again after it is replugged elsewhere.

## API support

| Supported | Not supported |
|---|---|
| `requestDevice` (filters, exclusion filters), `getDevices`, `forget` | `connect` / `disconnect` events |
| `open`, `close`, `reset` | Isochronous transfers |
| `selectConfiguration`, `claimInterface`, `releaseInterface`, `selectAlternateInterface` | Cross-origin and same-origin frames (top-level pages only) |
| `controlTransferIn/Out`, bulk and interrupt `transferIn/Out`, `clearHalt` | Linux and macOS installer |

Differences from Chromium: one `transferIn` returns at most 4 MiB; control transfers time out after 5 s;
bulk and interrupt transfers have no timeout; USB hubs are not listed; configuration and interface name
strings are always `null`.

`navigator.usb.wusbfff.ping()` is a non-standard diagnostic that resolves to
`{ extensionVersion, hostVersion, ms }`.

## How it works

```
page ──postMessage──> content.js ──runtime message──> background.js ──WebSocket──> host.py ──libusb──> USB
 inject.js             device chooser                  per-site permissions
 (navigator.usb)                                       └── native messaging: starts host.py, receives port + token
```

Native messaging is used only to start the helper. Data travels as binary frames over a WebSocket on
`127.0.0.1`, with no base64 and no 1 MB message cap. A frame in either direction is:

```
u32 little-endian header length | JSON header (UTF-8) | raw payload
request:  {"id": n, "op": "...", "args": {...}}
response: {"id": n, "ok": true, "result": ...}  or  {"id": n, "ok": false, "error": {"name", "message"}}
```

The helper exits when Firefox closes the native messaging pipe.

## Security and privacy

- A site can only use devices you picked in the extension's chooser. The chooser is drawn in a closed shadow
  root, accepts only real clicks and needs a user gesture.
- Permissions are stored per origin in `browser.storage.local` and checked in the background script on every
  device operation.
- The helper listens on `127.0.0.1` only and accepts a WebSocket only with an
  `Origin: moz-extension://…` header and the random token generated for that run.
- No analytics, telemetry or data collection. The extension makes no requests to the internet; the installer
  downloads this repository from GitHub and Python packages from PyPI.

Please report problems at <https://github.com/ospab/wusbfff/issues>.

## Development

| Path | Contents |
|---|---|
| `extension/` | Firefox extension (plain JavaScript, no build step) |
| `host/` | Native helper |
| `docs/` | Status page |
| `tester/` | Tester page: sources in `src/`, React in `vendor/`, built `index.html` |
| `get.ps1`, `install.ps1`, `install.cmd`, `uninstall.ps1` | Installer scripts |
| `package.ps1` | Builds `dist\` |

```powershell
npx web-ext lint --source-dir extension   # needs Node.js
.\package.ps1                             # dist\wusbfff-<version>.xpi and ...-windows.zip (PowerShell 7)
node tester\build.js                      # rebuild tester\index.html (fetches esbuild through npx)
```

`package.ps1` deletes and recreates `dist\`. To try installer changes without installing anything, set
`$env:WUSBFFF_DRY_RUN = "1"` before running `get.ps1`; it stops after downloading the package.

Publishing to the Mozilla add-on store: [RELEASE.md](RELEASE.md).

## License

GNU Affero General Public License v3 (`AGPL-3.0-only`), see [LICENSE](LICENSE). The tester page bundles
React, which is MIT-licensed.

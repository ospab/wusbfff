# Releasing wusbfff to addons.mozilla.org (AMO)

Everything needed to publish the extension, in order. `[x]` means done and checked, `[ ]` still to do.
State as of 2026-11-26, version 0.2.0.

## 1. Pre-flight checklist

Code and package
- [x] `npx web-ext lint --source-dir extension`: 0 errors, 1 warning (Firefox for Android minimum version, see section 5)
- [x] Plain, unminified JavaScript only (`background.js`, `content.js`, `inject.js`, `popup.js`): no build step, no source upload needed
- [x] No remote code and no internet requests from the extension (only `ws://127.0.0.1` to its own helper)
- [x] `data_collection_permissions: none` declared; `strict_min_version` 140
- [x] Content scripts run in the top-level frame only (`all_frames: false`)
- [x] `requestDevice` requires a user gesture and a trusted click in the chooser; per-origin permissions are enforced in the background script
- [x] The helper's WebSocket accepts only `Origin: moz-extension://` plus a per-run random token, on 127.0.0.1
- [x] `.\package.ps1` produces `dist\wusbfff-<version>.xpi` and `dist\wusbfff-<version>-windows.zip`

Testing (not done yet)
- [ ] Packaged add-on in a clean Firefox profile: setup popup, then status page all green
- [ ] `install.ps1` end to end on a machine without a previous install, including the Python/winget path
- [ ] `uninstall.ps1`
- [ ] Real hardware: a Quest with a WebUSB site (currently failing, see known issues)

Publishing prerequisites (not done yet)
- [ ] GitHub release with the `-windows.zip` (section 3)
- [ ] GitHub Pages enabled for the status page (section 3); the listing and reviewer notes link to it
- [ ] Screenshots (section 6)

Fixed decisions
- **Add-on ID:** `wusbfff@wusbfff.ospab.org`. It can never change after the first upload or signing. It is set in
  `extension/manifest.json` and in `install.ps1` (`allowed_extensions`); the two must match.
- **License:** GNU AGPL v3 (`LICENSE`, `AGPL-3.0-only` SPDX headers).
- **Support URL:** <https://github.com/ospab/wusbfff/issues>
- **First run:** the add-on opens a setup page (same view as the toolbar popup). If the helper is missing it offers to copy the
  install command, download `install-wusbfff.cmd`, or open GitHub. The extension never runs anything.
- **Installer:** can install Python through winget after asking; installs the helper; checks for a WinUSB driver but does not
  install one.

Known issues (disclose them in the listing)
- Meta Quest and other composite devices: libusb on Windows opens every interface, so another program holding one
  (`OVRService`, an ADB server) causes `SecurityError: Access denied`. Not fixed. The workaround (stop those programs) is
  not yet confirmed on hardware. **Consider fixing this before a public listing**: Quest tools are the main use case.
- No `connect` / `disconnect` events, no isochronous transfers, no frames.
- Windows only.

## 2. One-time AMO setup

1. Create or sign in to a Mozilla account at <https://addons.mozilla.org/developers/>.
2. Enable two-factor authentication (required for developers).
3. Only for command-line signing: create API credentials at <https://addons.mozilla.org/developers/addon/api/key/>.
   Keep them out of the repository:
   ```powershell
   $env:WEB_EXT_API_KEY = "user:12345:67"
   $env:WEB_EXT_API_SECRET = "<secret>"
   ```

## 3. Build and publish the helper first

Reviewers and users need the helper, so publish it **before** submitting the add-on.

1. Set the version in `extension/manifest.json` and, if the helper changed, `VERSION` in `host/host.py`.
2. Check and build (PowerShell 7, Node.js):
   ```powershell
   npx web-ext lint --source-dir extension    # must show 0 errors
   .\package.ps1                              # deletes and recreates dist\
   ```
3. Commit, push, tag and create the release:
   ```powershell
   git tag v<version>
   git push origin main v<version>
   gh release create v<version> dist\wusbfff-<version>-windows.zip --title "v<version>" --notes "<what changed>"
   ```
4. Once only: enable GitHub Pages (repository Settings → Pages → Source: `main`, folder `/docs`) and check that
   <https://ospab.github.io/wusbfff/> loads.
5. Verify the one-line installer now downloads the release (the first line of its output is the URL).

From the first release on, `get.ps1` installs the **latest release**, not `main`: helper fixes reach users only after a new release.

## 4. Do not burn the version number

AMO accepts each version number once, across the listed and unlisted channels. Upload the version you intend to list
**without** running `.\package.ps1 -Sign` for it. If you already signed it privately, raise the version first.

## 5. Submit the listing

Go to <https://addons.mozilla.org/developers/addon/submit/distribution>.

1. **Distribution:** *On this site* for a public listing. (*On your own*, or `.\package.ps1 -Sign`, gives a private signed build.)
2. **Upload** `dist\wusbfff-<version>.xpi` (the unsigned one) and wait for validation.
3. **Compatibility:** select desktop Firefox only. Untick *Firefox for Android*: native messaging is not available there.
   This is also why the lint warning about Android can be ignored.
4. **Source code:** answer *No*; nothing is minified, bundled or transpiled.
5. **Listing details:** section 6.
6. **License:** GNU AGPL v3. If the preset list does not offer it, choose a custom license and link to
   <https://github.com/ospab/wusbfff/blob/main/LICENSE>.
7. **Notes for reviewers:** section 7.
8. Submit. Answer reviewer feedback by uploading a new version.

## 6. Listing content (copy-paste)

**Name** (max 50 characters): `wusbfff - WebUSB for Firefox`

**Summary** (max 250 characters):
> Adds WebUSB (navigator.usb) to Firefox using a free local helper app (Windows), so web tools for Android/ADB and other USB devices can talk to the devices you choose.

**Description:**
```
Firefox does not implement WebUSB. wusbfff adds the navigator.usb API to Firefox for web apps that rely on it,
such as ADB-in-the-browser tools and firmware flashers.

REQUIRES A SEPARATE HELPER PROGRAM (Windows only)
Firefox extensions cannot access USB hardware, so a small open-source helper (Python + libusb) runs on your computer
and performs the USB transfers. You install it yourself, once.

Setup
1. Install this extension. A setup page opens and tells you whether the helper is found.
2. If it is not, copy the command shown there into PowerShell:
   irm https://raw.githubusercontent.com/ospab/wusbfff/main/get.ps1 | iex
   (or download and double-click the offered .cmd file). No administrator rights are needed; the installer asks
   before installing Python if you do not have it.
3. Press "Check again".

Your device also needs a WinUSB-compatible driver (for example Meta's or Google's ADB driver).

Privacy and safety
- Sites can only reach devices you pick in the extension's own chooser dialog.
- Permissions are remembered per website; a site can give them up with device.forget().
- No analytics, no telemetry, no data collection. USB data stays on your computer.

Supported: requestDevice with filters, getDevices, forget, open/close, reset, configurations, interfaces, control,
bulk and interrupt transfers, clearHalt.
Not supported: connect/disconnect events, isochronous transfers, pages inside frames.

Known issue: with Meta Quest headsets, opening the device can fail with "Access denied" while Meta's PC software or an
ADB server is running.

Source code, help and issues: https://github.com/ospab/wusbfff
License: GNU AGPL v3.
```

**Categories:** Web Development (secondary: Other)
**Tags:** webusb, usb, adb, quest, developer
**Support site:** `https://github.com/ospab/wusbfff/issues`
**Homepage:** `https://github.com/ospab/wusbfff`

**Privacy policy** (paste into the privacy policy field):
```
wusbfff does not collect, store, transmit or share any personal data or usage data. The extension stores, locally in your
browser, which websites you have allowed to access which USB devices (browser.storage.local); the stored device
identifier consists of vendor ID, product ID and serial number (or USB position). USB data is exchanged only between the
web page you are using, the extension, and the helper program on your own computer over the loopback interface
(127.0.0.1). Nothing is sent to the developer. The optional installer, which you run yourself, downloads the helper from
GitHub and its dependencies from PyPI (and Python through winget if you agree); those services have their own policies.
```

**Screenshots** (at least one; 1280x800 or larger works well):
1. The device chooser on a real site.
2. The status page with all checks green.
3. The setup popup.

**Icon:** `extension/icon.svg`, taken from the manifest.

## 7. Notes for reviewers (paste into the submission)

```
This extension implements WebUSB (navigator.usb) for Firefox. It needs a local native messaging host because Firefox
extensions cannot access USB devices.

Architecture
- inject.js (MAIN world, document_start) defines navigator.usb and forwards calls with window.postMessage. It also adds a
  diagnostic navigator.usb.wusbfff.ping() that returns the extension and host versions.
- content.js (isolated world) relays to background.js and draws the device chooser in a closed shadow root. The chooser
  accepts only trusted (isTrusted) clicks and requires transient user activation.
- background.js enforces per-origin device permissions (storage.local) on every device operation.
  runtime.connectNative("wusbfff") is used only to start the host and receive a loopback port and random token; data then
  goes over a binary WebSocket to ws://127.0.0.1:<port>. The host rejects any WebSocket whose Origin is not
  moz-extension:// or whose first message lacks the token.
- popup.html / popup.js: toolbar popup, also opened in a tab on first install. It pings the host. If the host is missing it
  shows setup instructions: a button that copies a PowerShell command to the clipboard, a download link for a small .cmd
  file containing that same command (built locally as a Blob), and a link to GitHub.
- The extension does not execute anything and fetches no remote code. The host (host/host.py, Python + pyusb + libusb,
  source in the repository) is installed by the user, who runs the installer manually.

Permissions
- nativeMessaging: start and talk to the user-installed host.
- storage: remember which sites may access which devices.
- Content scripts on https://*/*, http://localhost/*, http://127.0.0.1/*: navigator.usb has to exist on any secure page,
  as in Chromium. It is exposed only in secure contexts and top-level frames.

All JavaScript is hand-written and unminified; there is no build step.

Testing without special hardware (Windows)
1. Install the host: download the -windows.zip from https://github.com/ospab/wusbfff/releases, unzip it and run
   install.ps1 (it can install Python 3 through winget).
2. Install the extension and open https://ospab.github.io/wusbfff/ . All checks should pass.
3. To see the chooser, serve the tester folder from the zip (py -3 -m http.server 8080 --directory tester), open
   http://localhost:8080 and click "requestDevice (all)".
```

## 8. After approval

1. Install from the AMO page in a clean profile; run the setup popup and the status page.
2. Add the AMO link to `README.md` and replace its "not yet published" notes.

## 9. Shipping updates

1. Make the change and raise `version` in `extension/manifest.json`.
2. If the helper changed: raise `VERSION` in `host/host.py` and publish a new GitHub release (section 3). Keep the new
   extension working with the previous helper where possible, since users update the two separately. Mention in the
   release notes that the installer has to be run again.
3. Lint, package, then AMO Developer Hub → the add-on → *Upload New Version*. Firefox updates installed copies after approval.
4. Update `README.md` and this file.

## 10. References

- Developer documentation: <https://extensionworkshop.com/>
- Add-on policies: <https://extensionworkshop.com/documentation/publish/add-on-policies/>
- `web-ext`: <https://extensionworkshop.com/documentation/develop/web-ext-command-reference/>
- Native messaging: <https://developer.mozilla.org/docs/Mozilla/Add-ons/WebExtensions/Native_messaging>

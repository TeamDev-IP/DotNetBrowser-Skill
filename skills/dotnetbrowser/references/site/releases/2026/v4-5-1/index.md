# DotNetBrowser 4.5.1

Version 4.5.1 · Posted on 2026-12-04

## .NET 11 support

DotNetBrowser now fully supports .NET 11.

## Linux Chromium directory

On Linux, DotNetBrowser now extracts Chromium binaries to a private per-user
directory. This prevents another local user from placing binaries in the shared
default temporary directory for a DotNetBrowser application to run.

The default location has changed from `/tmp/dotnetbrowser-chromium` to
`~/.local/share/.DotNetBrowser/chromium`. The binaries are extracted again on
the first start after the update. The old directory is not removed.

Service or container accounts without a usable absolute home directory must
set `EngineOptions.ChromiumDirectory` to a private directory. Engine creation
can also fail if the default path has unsafe ownership or permissions. In that
case, set `ChromiumDirectory` to a private directory. See the
[Engine guide][guides-chromium-directory] for configuration details.

## Chromium 158.0.8127.108

We upgraded Chromium to a newer version, which introduces 230 security fixes.
Among them:

* [CVE-2026-134401: Improper input validation in Variations][cve-2026-134401]
* [CVE-2026-141751: Use after free in Writing Assistance][cve-2026-141751]
* [CVE-2026-141729: Buffer overflow in ANGLE][cve-2026-141729]
* [CVE-2026-141885: Buffer overflow in ANGLE][cve-2026-141885]
* [CVE-2026-141848: Use after free in WebXR][cve-2026-141848]

See the Chromium release announcements for more details.

* [November 23][chromium-nov-23-2026]
* [December 1][chromium-dec-1-2026]

## Quality enhancements

* DirectComposition is now enabled by default on Windows.
* License errors now report where the key was found or which locations were
  checked.
* Fixed cases where a hardware-accelerated Avalonia view on Linux did not
  report focus loss or accept keyboard input after switching applications.
* Screen sharing requests no longer block later requests after a handler
  failure, a reload with the source-selection dialog open, or an attempt to
  show the dialog without a browser view.
* Screen and window capture sessions now report when sharing ends outside the
  application. Stopped sessions are removed from the session collection, and
  stopping an ended session no longer crashes the browser.
* Capture sessions started through the standard source-selection dialog are
  now reported to the application.
* On Linux with Wayland, a screen or window capture session selected by a
  handler now starts after the user chooses a source in the system dialog.
* Loading a page or closing a browser after accessing thousands of DOM nodes
  is now faster.
* JavaScript can now read and write elements of one-dimensional .NET arrays
  and convert them to JavaScript arrays or sets. Byte arrays continue to use
  `ToJsArrayBuffer()`.
* Fixed JavaScript conversion helpers for .NET value types in Native AOT.
  Promises created from `async Task` methods now resolve with `null`.
* A JavaScript name conversion handler no longer breaks calls to .NET
  delegates or JavaScript promise callbacks.
* JavaScript can now pass numbers and `null` to nullable numeric .NET types.
  Conversion helpers are also available for iterator results and collection
  types derived from .NET collections. Calls to overloaded methods can now
  select a nullable numeric overload that was previously unreachable.
* `AudioDataCapturedEventArgs.Timestamp` now advances by the buffer duration for
  continuous audio data, avoiding shorter timestamp steps when no samples are
  lost.
* In the off-screen rendering mode, the first click into a PDF shown in an
  `<iframe>` now focuses the PDF viewer frame, so keyboard input goes to the
  viewer.

[guides-chromium-directory]: https://teamdev.com/dotnetbrowser/docs/guides/gs/engine/#chromium-binaries-directory
[cve-2026-134401]: https://nvd.nist.gov/vuln/detail/CVE-2026-134401
[cve-2026-141751]: https://nvd.nist.gov/vuln/detail/CVE-2026-141751
[cve-2026-141729]: https://nvd.nist.gov/vuln/detail/CVE-2026-141729
[cve-2026-141885]: https://nvd.nist.gov/vuln/detail/CVE-2026-141885
[cve-2026-141848]: https://nvd.nist.gov/vuln/detail/CVE-2026-141848
[chromium-nov-23-2026]: https://chromereleases.googleblog.com/2026/11/stable-channel-update-for-desktop_01734282054.html
[chromium-dec-1-2026]: https://chromereleases.googleblog.com/2026/12/stable-channel-update-for-desktop.html

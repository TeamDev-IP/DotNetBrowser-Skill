# DotNetBrowser 4.6.1

Version 4.6.1 · Posted on 2026-12-17

## Linux user data directory

On Linux, when `EngineOptions.UserDataDirectory` is not set, DotNetBrowser
now creates the temporary user data directory with private permissions. The
default location has changed from `~/.local/share/.DotNetBrowser/data/<guid>`
to `~/.local/share/.DotNetBrowser/temp/<guid>`.

Generated directories left by a killed or crashed application are removed
on a later engine start when they are no longer in use. Directories created
by earlier versions under `data` are not removed.

If the current user has no absolute home directory, the generated directory
is placed under the Chromium directory. Its privacy depends on the permissions
of that directory. Applications can set `EngineOptions.UserDataDirectory` to
use a directory of their choice.

## Chromium 159.0.8154.108

We upgraded Chromium to a newer version, which introduces 236 security fixes.
Among them:

* [CVE-2026-153134: Use after free in Tint][cve-2026-153134]
* [CVE-2026-153207: Use after free in Tint][cve-2026-153207]
* [CVE-2026-153241: Buffer overflow in Tint][cve-2026-153241]
* [CVE-2026-153227: Expired pointer dereference in Tint][cve-2026-153227]
* [CVE-2026-153205: Incorrect authorization in Workers][cve-2026-153205]

See the Chromium [release announcement][chromium-dec-15-2026] for more
details.

## Quality enhancements

* Fixed Korean text composition in an Avalonia off-screen view on Linux with
  Fcitx 5. Chromium's GTK input method is now disabled for Linux off-screen
  engines to avoid conflicting with Avalonia's input method. This also affects
  hardware-accelerated browsers and DevTools created in such an engine, where
  GTK input methods, including dead keys, are unavailable.
* A failed spell-check dictionary download no longer crashes the browser or
  leaves other language requests waiting for a result. Languages removed while
  the download was in progress are no longer restored by the failure.

[cve-2026-153134]: https://nvd.nist.gov/vuln/detail/CVE-2026-153134
[cve-2026-153207]: https://nvd.nist.gov/vuln/detail/CVE-2026-153207
[cve-2026-153241]: https://nvd.nist.gov/vuln/detail/CVE-2026-153241
[cve-2026-153227]: https://nvd.nist.gov/vuln/detail/CVE-2026-153227
[cve-2026-153205]: https://nvd.nist.gov/vuln/detail/CVE-2026-153205
[chromium-dec-15-2026]: https://chromereleases.googleblog.com/2026/12/stable-channel-update-for-desktop_0515809033.html

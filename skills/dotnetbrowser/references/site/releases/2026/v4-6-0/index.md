# DotNetBrowser 4.6.0

Version 4.6.0 · Posted on 2026-12-09

## Deferred response headers

An intercept request handler can now return before it knows the HTTP status
code and the response headers. Create a deferred job, return it from the
handler, and supply the status code and the headers later from any thread.
This way, a handler that forwards requests to another server no longer delays
other intercepted requests:

```csharp
DeferredUrlRequestJob deferredJob =
    p.Network.CreateDeferredUrlRequestJob(p.UrlRequest);

Task.Run(async () =>
{
    // Get the status code, headers, and body, for example, from another server.
    UrlRequestJob job = deferredJob.Start(options);
    await job.WriteAsync(body);
    job.Complete();
});

return InterceptRequestResponse.Intercept(deferredJob);
```

See the [Engine guide][guides-deferred-headers] for details.

[guides-deferred-headers]: https://teamdev.com/dotnetbrowser/docs/guides/gs/engine/#supplying-response-headers-later

## Breaking changes

### Removed permission type

Chromium 159 removed the top-level storage access permission type. As a result,
`PermissionType.TopLevelStorageAccess` has been removed from DotNetBrowser.

If your application refers to this enum constant, remove that handling during
the upgrade. Chromium no longer exposes this permission type to DotNetBrowser.

See the [migration guide][guides-migration-4-6-0] for details.

## Chromium 159.0.8154.59

We upgraded Chromium to a newer version, which introduces 273 security fixes.
Among them:

* [CVE-2026-147933: Buffer overflow in ANGLE][cve-2026-147933]
* [CVE-2026-148045: Buffer overflow in Dawn][cve-2026-148045]
* [CVE-2026-147989: Use of uninitialized variable in Dawn][cve-2026-147989]
* [CVE-2026-147913: Use after free in ANGLE][cve-2026-147913]
* [CVE-2026-147976: Uninitialized resource in Internals][cve-2026-147976]

See the Chromium [release announcement][chromium-dec-8-2026] for more
details.

## Quality enhancements

* Closing browsers, deleting frames, and closing an engine with open browsers on
  macOS no longer takes seconds.
* In the `RenderingMode.HardwareAccelerated` rendering mode on Windows, a newly
  shown `BrowserView` is no longer clipped to 1×1 pixels for up to 150 ms.
  The view becomes visible and can receive mouse clicks as soon as it is shown.
* Fixed transparent frames in off-screen rendering with software compositing
  when running in session 0, such as a service, on Windows 11 22H2 or later and
  Windows Server 2025.
* An `XPathException` thrown when reading an `IXPathResult` property now
  contains the actual error message instead of `errorMessage`.
* JavaScript now receives the original message when an injected .NET method
  throws an exception. The message is available to the web page and may contain
  sensitive information.
* JavaScript promises can now resolve with .NET objects that do not have a
  `then` member. Promises created from tasks reject unsupported results, such
  as `DateTime`, instead of remaining pending.
* Converting an injected .NET object to a JavaScript string now calls its
  `ToString()` method. Exceptions are converted to their messages.

[cve-2026-147933]: https://nvd.nist.gov/vuln/detail/CVE-2026-147933
[cve-2026-148045]: https://nvd.nist.gov/vuln/detail/CVE-2026-148045
[cve-2026-147989]: https://nvd.nist.gov/vuln/detail/CVE-2026-147989
[cve-2026-147913]: https://nvd.nist.gov/vuln/detail/CVE-2026-147913
[cve-2026-147976]: https://nvd.nist.gov/vuln/detail/CVE-2026-147976
[chromium-dec-8-2026]: https://chromereleases.googleblog.com/2026/12/stable-channel-update-for-desktop_01009249016.html
[guides-migration-4-6-0]: https://teamdev.com/dotnetbrowser/migration/within-v4/v4-5-1-v4-6-0/

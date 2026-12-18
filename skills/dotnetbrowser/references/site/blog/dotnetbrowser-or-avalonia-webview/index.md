# DotNetBrowser or Avalonia&#39;s WebView

With Avalonia 12, the Avalonia team made its web view free and [open
source][av-12]. It's the MIT-licensed `NativeWebView` control from
the [Avalonia.Controls.WebView][av-nuget] package. In this article, we call
it Avalonia's WebView.

So, to embed a web browser in an Avalonia UI app, you can now pick
Avalonia's WebView or [DotNetBrowser][dnb]. Avalonia's WebView is free and uses
the browser engine of the OS. DotNetBrowser is a commercial
browser control that brings its own Chromium.

We compare the two controls by engine, off-screen rendering, APIs, and
support, and tell you when Avalonia's WebView is all you need. We tested
Avalonia.Controls.WebView 12.1 and DotNetBrowser 4.6 in Avalonia 12.2 and
verified the facts about Avalonia's WebView on December 11, 2026.

We've also compared DotNetBrowser with [WebView2][webview2-article] and
[CefSharp][cefsharp-article].

## In a nutshell

<div class="table-wrapper comparison-table">

|                      | Avalonia's WebView                                                                     | DotNetBrowser                           |
|:---------------------|:---------------------------------------------------------------------------------------|:----------------------------------------|
| License              | Free, MIT                                                                              | Commercial                              |
| Platforms            | Windows, macOS, Linux, iOS, Android                                                    | Windows, macOS, Linux                   |
| Engine               | WebView2 (Chromium) on Windows; WKWebView (WebKit) on macOS; WebKitGTK or WPE on Linux | Chromium on all three                   |
| Engine comes from    | The OS; may need installing on Windows 10 and Linux                                    | Your app: about 160–210 MB per platform |
| Off-screen rendering | Linux with WPE; experimental on Windows and with WebKitGTK; not on macOS               | Windows, macOS, and Linux               |
| DOM API              | No, JavaScript only                                                                    | Yes                                     |
| Network interception | Change request headers only                                                            | Change headers and replace responses    |
| Technical support    | Community on GitHub; private support in the paid Enterprise plan                       | Yes, confidential, with SLA             |

</div>

Avalonia's WebView is enough when:

* You want a free control that adds no browser engine to your app.
* Your app also runs on iOS or Android.
* You show web content or run an OAuth sign-in flow, and a different
  engine on each OS is fine for you.
* You don't need to draw Avalonia controls over web content on Windows or macOS,
  work with the DOM from C#, or replace network responses.

Choose DotNetBrowser when:

* Your app must render web content with the same engine on every OS, and
  you want to control the engine version yourself.
* You need to draw Avalonia controls over web content on Windows, macOS, and
  Linux.
* You need to work with the DOM from C# or replace network responses.

## Engine

Avalonia's WebView doesn't include a browser engine. It uses the [one
the OS provides][av-engines]: WebView2 (Chromium) on Windows, WKWebView
(WebKit) on macOS, and WebKitGTK or WPE WebKit on Linux. WebView2 is part of
Windows 11 and may need to be installed on Windows 10. On Linux, one of
the two must be installed. The control also runs on iOS and Android,
where it uses the web view of the OS.

The upside is that the OS vendor updates the engine, security
fixes included, without a new release of your app. The downside is
that your pages run in Chromium on Windows and in WebKit on macOS and Linux,
in whatever version the user's machine has. The two engines don't support
the same web features: for example, Chromium supports [WebUSB][mdn-webusb]
and [Web Serial][mdn-serial], and WebKit doesn't.

On Windows, you can pin the version.
The [`BrowserExecutableFolder`][av-environment] option points
the control to a [Fixed Version][webview2-fixed] of the WebView2
runtime that you ship with your app. Microsoft says this runtime makes your app
package over 250 MB larger. It also gets security fixes only when you release
a new version of your app.

DotNetBrowser runs the same Chromium on Windows, macOS, and Linux.
The Chromium binaries [come in NuGet packages][dnb-deployment], so
the version is the one you build with, and the user doesn't
install a browser engine. The cost is size. In DotNetBrowser 4.6,
the binaries add about 160–210 MB to your app for each platform. To get
Chromium security fixes, you update DotNetBrowser and release a new version
of your app.

## Off-screen rendering

When Avalonia's WebView doesn't render off-screen, it shows web content in
a native window that sits on top of your Avalonia window. The page
hides anything Avalonia draws there: an overlay panel, a loading
indicator, or the scroll bar of a parent control. This is known as
the [airspace problem][av-airspace].

Off-screen rendering solves this problem. The engine renders the page
into memory, and Avalonia draws the result like any other control.

![An Avalonia panel over Avalonia's WebView and DotNetBrowser][img-overlay]
<p class="image-caption">One Avalonia panel placed over both controls on
Windows. Avalonia’s WebView in its default mode (left) hides it. DotNetBrowser
in off-screen mode (right) shows it.</p>

As the [Avalonia FAQ][av-faq] says, Avalonia's WebView always renders
off-screen on Linux with WPE WebKit. On Windows and on Linux with WebKitGTK,
off-screen rendering is experimental, and you turn it on with
the `ExperimentalOffscreen` option. On macOS, it isn't supported yet.

DotNetBrowser has two rendering modes. In the hardware-accelerated mode, it
embeds a native window as well. The off-screen mode works on Windows,
macOS, and Linux, and you enable it with one option:

```csharp
IEngine engine = EngineFactory.Create(new EngineOptions.Builder
{
    RenderingMode = RenderingMode.OffScreen
}.Build());
```

Off-screen rendering copies each frame to memory, which costs some performance
compared to the hardware-accelerated mode. The [rendering modes
guide][dnb-rendering] describes both.

## APIs

Avalonia's WebView covers [the basics][av-nativewebview]: navigation,
running JavaScript, messages from JavaScript to .NET, cookies,
[DevTools][av-environment], and printing to PDF. For anything else, it gives you
the [native handle][av-interop] of the engine, and you write
the interop code for each OS yourself. DotNetBrowser has its own APIs for
many other features, for example [downloads][dnb-downloads], [HTTP and proxy
authentication][dnb-auth], [zoom][dnb-zoom], and [screenshots of web
pages][dnb-screenshots].

### DOM access

Avalonia's WebView works with the page only through JavaScript. Its
[`InvokeScript`][av-nativewebview] method runs a script and returns
the result as a string.

DotNetBrowser has a typed [DOM API][dnb-dom]. You find elements, read and
change them, and simulate events from C#:

```csharp
IDocument document = browser.MainFrame.Document;
IElement button = document.GetElementById("submit");
button.Click();
```

### Network interception

In Avalonia's WebView, the [`WebResourceRequested`][av-nativewebview] event
gives you the request's URL, method, and headers. You can change
the headers, although on some platforms and requests they are read-only.
You can cancel a page navigation, but you can't answer a request with
your own response. That's an [open feature request][av-53].

DotNetBrowser lets you answer a request with your own response. In
the engine options, you register a [handler][dnb-intercept] for
a URL scheme like `https`. The handler either lets a request
through or returns the headers and body you build in C#.

## Support

Avalonia's WebView is an open-source project, so you report bugs and ask
questions in its [GitHub repository][av-repo]. Avalonia's paid [Enterprise
plan][av-pricing] adds private support with contracted response times.
The engines themselves come from Microsoft, Apple, and the WebKit
project.

DotNetBrowser has a private helpdesk system where reports from clients
remain confidential. The guaranteed first response time, or SLA, is one
business day. Support covers both the .NET library and its Chromium engine.

## Try for free



Get your [free license][evaluate] and choose a quick start guide. It takes
5 minutes to start using DotNetBrowser:

* [DotNetBrowser in Avalonia 12][in-avalonia12]
* [DotNetBrowser in Avalonia 11][in-avalonia]

[dnb]: https://teamdev.com/dotnetbrowser?utm_campaign=dotnetbrowser-or-avalonia-webview&utm_medium=article&utm_source=product-blog
[evaluate]: https://teamdev.com/dotnetbrowser?utm_campaign=dotnetbrowser-or-avalonia-webview&utm_medium=article&utm_source=product-blog#evaluate
[in-avalonia12]: https://teamdev.com/dotnetbrowser/docs/quickstart/avalonia12/?utm_campaign=embedded-browser&utm_medium=article&utm_source=product-blog
[in-avalonia]: https://teamdev.com/dotnetbrowser/docs/quickstart/avalonia/?utm_campaign=embedded-browser&utm_medium=article&utm_source=product-blog
[dnb-deployment]: https://teamdev.com/dotnetbrowser/docs/guides/gs/deployment/
[dnb-rendering]: https://teamdev.com/dotnetbrowser/docs/guides/gs/browser-view/#rendering
[dnb-dom]: https://teamdev.com/dotnetbrowser/docs/guides/gs/dom/
[dnb-intercept]: https://teamdev.com/dotnetbrowser/docs/guides/gs/engine/#intercept-request-per-uri-scheme
[dnb-downloads]: https://teamdev.com/dotnetbrowser/docs/guides/gs/downloads/
[dnb-auth]: https://teamdev.com/dotnetbrowser/docs/guides/gs/authentication/
[dnb-zoom]: https://teamdev.com/dotnetbrowser/docs/guides/gs/zoom/
[dnb-screenshots]: https://teamdev.com/dotnetbrowser/docs/guides/gs/content/#taking-bitmap-of-a-web-page
[webview2-article]: https://teamdev.com/dotnetbrowser/blog/dotnetbrowser-or-webview2/
[cefsharp-article]: https://teamdev.com/dotnetbrowser/blog/dotnetbrowser-or-cefsharp/
[av-nuget]: https://www.nuget.org/packages/Avalonia.Controls.WebView/
[av-12]: https://avaloniaui.net/blog/avalonia-12
[av-engines]: https://docs.avaloniaui.net/docs/app-development/embedding-web-content
[av-interop]: https://docs.avaloniaui.net/docs/app-development/embedding-web-content#native-browser-interop
[av-environment]: https://docs.avaloniaui.net/controls/web/webview-environment
[av-faq]: https://docs.avaloniaui.net/tools/faq#webview
[av-airspace]: https://github.com/AvaloniaUI/Avalonia.Controls.WebView/issues/24
[av-nativewebview]: https://docs.avaloniaui.net/controls/web/nativewebview
[av-53]: https://github.com/AvaloniaUI/Avalonia.Controls.WebView/issues/53
[av-repo]: https://github.com/AvaloniaUI/Avalonia.Controls.WebView
[av-pricing]: https://avaloniaui.net/pricing
[mdn-webusb]: https://developer.mozilla.org/en-US/docs/Web/API/WebUSB_API#browser_compatibility
[mdn-serial]: https://developer.mozilla.org/en-US/docs/Web/API/Web_Serial_API#browser_compatibility
[webview2-fixed]: https://learn.microsoft.com/microsoft-edge/webview2/concepts/distribution#the-fixed-version-runtime-distribution-mode
[img-overlay]: https://teamdev.com/dotnetbrowser/blog/dotnetbrowser-or-avalonia-webview/avalonia-overlay.webp

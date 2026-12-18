
# Browser

**Lead**
This guide describes how to create, use, and close `Browser`.
 

Refer to the [Architecture](https://teamdev.com/dotnetbrowser/docs/guides/architecture/) guide for more information on DotNetBrowser architecture, its main components, and their interaction.

## Creating a browser

To create a new `IBrowser` instance, use the `IProfile.CreateBrowser()` method. For example:


**C#**
```csharp
IBrowser browser = engine.Profiles.Default.CreateBrowser();
```

**VB**
```vb
Dim browser As IBrowser = engine.Profiles.Default.CreateBrowser()
```



If you use `IEngine.CreateBrowser()` method then the browser is created under the default profile. However, this approach is obsolete, and it's recommended to use the corresponding profile instance instead.

This method performs the following actions:

1. Creates a new `IBrowser` instance.
2. Loads the `about:blank` web page in it and waits until the web page is completely loaded.

## Disposing a browser

The `IBrowser` instance runs in the *Chromium Main* process and allocates memory and system resources to be released. When an `IBrowser` instance is no longer needed, dispose it using the `IBrowser.Dispose()` method. As a result, all the allocated memory and system resources are released. See the code sample below:


**C#**
```csharp
IBrowser browser = engine.Profiles.Default.CreateBrowser();
// ...
browser.Dispose();
```

**VB**
```vb
Dim browser As IBrowser = engine.Profiles.Default.CreateBrowser()
' ...
browser.Dispose()
```



**Note**
An attempt to use an already disposed `IBrowser` instance leads to the `ObjectDisposedException`.


The `IBrowser` instance is disposed automatically in the following cases:

1. When its parent `IEngine` instance is disposed or crashed unexpectedly.
2. When this `IBrowser` instance is a [pop-up](https://teamdev.com/dotnetbrowser/docs/guides/gs/popups/) that is closed from JavaScript using `window.close()`.

Use the `Disposed` event to be notified when the `IBrowser` instance is disposed. See the code sample below:


**C#**
```csharp
browser.Disposed += (sender, e) => { };
```

**VB**
```vb
AddHandler browser.Disposed, Sub(s, e)
End Sub
```



Use the `IsDisposed` property to check whether `IBrowser` is already disposed:


**C#**
```csharp
bool disposed = browser.IsDisposed;
```

**VB**
```vb
Dim disposed As Boolean = browser.IsDisposed
```



## Browser size

**Note**
By default, `IBrowser` size is empty. If you want to work with [DOM](https://teamdev.com/dotnetbrowser/docs/guides/gs/dom/) or [Find Text](https://teamdev.com/dotnetbrowser/docs/guides/gs/content/#finding-text) on a web page, set the browser size first.


To update the size of the `IBrowser`, please use its `Size` property. See the code sample below:


**C#**
```csharp
browser.Size = new Size(800, 600);
```

**VB**
```vb
browser.Size = New Size(800, 600)
```



**Note**
This method notifies Chromium that the size of the `IBrowser` instance has been changed. Chromium will update the DOM layout of the loaded web page and repaint its content asynchronously. It might take some time for the web page to be repainted after the property is set.


## Browser settings

It is possible to customize the browser settings through the `IBrowser.Settings` property. The browser settings can be used to disable images, plugins or JavaScript in the browser, hide scrollbars, disable application cache. See the code sample below:


**C#**
```csharp
// Disable all scripts.
browser.Settings.JavaScriptEnabled = false;
```

**VB**
```vb
' Disable all scripts.
browser.Settings.JavaScriptEnabled = False
```



### Specifying WebRTC IP Handling Policy 
DotNetBrowser allows to customize WebRTC IP handling policy. These are WebRTC policies available in DotNetBrowser:

 - `Default` - default Chromium behavior. When this policy is set, WebRTC can enumerate all interfaces and bind them to discover public interfaces.

 - `DefaultPublicInterfacesOnly` - tells the browser to send WebRTC traffic using the default public network adapter. This will be the VPN adapter for system-VPN users. WebRTC must use only the default route used by http.

 - `DefaultPublicAndPrivateInterfaces` - same as `DefaultPublicInterfacesOnly` except it allows WebRTC traffic through the default private interface to your local network as well.

 - `DisableNonProxiedUdp` - disables non-proxied UDP and forces proxy. This policy forces the use of a proxy and only allows WebRTC traffic over UDP proxies. It effectively disables WebRTC communication for most users depending on UDP proxy usage.


The following sample code demonstrates how to configure the WebRTC IP handling policy for a Browser instance:


**C#**
```csharp
browser.Settings.WebRtcIpHandlingPolicy = 
    WebRtcIpHandlingPolicy.DisableNonProxiedUdp;
```

**VB**
```vb
browser.Settings.WebRtcIpHandlingPolicy = 
    WebRtcIpHandlingPolicy.DisableNonProxiedUdp
```



### Dark mode

You can force the preffered color scheme on the webpage as follows:


**C#**
```csharp
// Forces dark mode.
browser.Settings.PreferredColorScheme = PreferredColorScheme.Dark;
// Forces light mode.
browser.Settings.PreferredColorScheme = PreferredColorScheme.Light;
```

**VB**
```vb
' Forces dark mode.
browser.Settings.PreferredColorScheme = PreferredColorScheme.Dark 
' Forces light mode.
browser.Settings.PreferredColorScheme = PreferredColorScheme.Light 
```



**Note**
The above settings will only be aplied on the websites which respect the `prefers-color-scheme` media query.


## User Agent

You can override the default [User Agent](https://teamdev.com/dotnetbrowser/docs/guides/gs/engine/#user-agent) string and configure `IBrowser` to use a custom string. See the code sample below:


**C#**
```csharp
browser.UserAgent = "<user-agent>";
```

**VB**
```vb
browser.UserAgent = "<user-agent>"
```



The same property can be used to get the current user agent string:


**C#**
```csharp
string userAgent = browser.UserAgent;
```

**VB**
```vb
Dim userAgent As String = browser.UserAgent
```



## User-Agent Client Hints

You can override the default [User-Agent Client Hints](https://teamdev.com/dotnetbrowser/api/4.6.1/api/DotNetBrowser.Profile.IProfile.UserAgentMetadata.html) string and configure `IBrowser` to use a custom set of values. See the code sample below:

**C#**
```csharp
UserAgentMetadata userAgentMetadata = new UserAgentMetadata.Builder
{
    Platform = "Windows",
    FullVersion = "140.0.7339.81",
    PlatformVersion = "10.0.0",
    BrandVersionList =
    { 
        new UserAgentBrandVersion.Builder 
            { Brand = "Chromium", Version = "140" }.Build() 
    },
    BrandFullVersionList =
    {
        new UserAgentBrandVersion.Builder
            { Brand = "Chromium", Version = "140.0.7339.81" }.Build()
    },
}.Build();

browser.UserAgentMetadata = userAgentMetadata;
```

**VB**
```vb
Dim builder = New UserAgentMetadata.Builder With {
        .Platform = "Windows",
        .FullVersion = "140.0.7339.81",
        .PlatformVersion = "10.0.0"
        }
builder.BrandVersionList.Add(
    New UserAgentBrandVersion.Builder With {
            .Brand = "Chromium",
            .Version = "140"
            }.Build())
builder.BrandFullVersionList.Add(
    New UserAgentBrandVersion.Builder With {
            .Brand = "Chromium",
            .Version = "140.0.7339.81"
            }.Build())

Dim userAgentMetadata = builder.Build()

browser.UserAgentMetadata = userAgentMetadata
```



## Remote debugging URL

To get the remote debugging URL for a web page loaded in a particular `IBrowser` instance, use the following approach:


**C#**
```csharp
string url = browser.DevTools.RemoteDebuggingUrl;
```

**VB**
```vb
Dim url As String = browser.DevTools.RemoteDebuggingUrl
```



**Note**
This approach returns a valid URL only if the `IEngine` is configured with the [Remote Debugging Port](https://teamdev.com/dotnetbrowser/docs/guides/gs/engine/#remote-debugging-port). Otherwise, the property value is null.


## DevTools

To show DevTools window programmatically without configuring [remote debugging port](https://teamdev.com/dotnetbrowser/docs/guides/gs/engine/#remote-debugging-port), use the following code:


**C#**
```csharp
browser.DevTools.Show();
```

**VB**
```vb
browser.DevTools.Show()
```



![DevTools](https://teamdev.com/dotnetbrowser/img/articles/guides/browser/devtools.webp)

## View page source

You can view source of the loaded web page or frame using the following method:


**C#**
```csharp
browser.MainFrame?.ViewSource();
```

**VB**
```vb
browser.MainFrame?.ViewSource()
```



The code above tells Chromium to create and open a popup window with the HTML source of the main frame.

![Page source](https://teamdev.com/dotnetbrowser/img/releases/2-7/page_source.webp)

## Mouse, keyboard, and touch events

DotNetBrowser allows to intercept the mouse, keyboard, and touch events before they are sent to the web page using the following handlers:

* `IBrowser.Mouse.Entered.Handler`
* `IBrowser.Mouse.Exited.Handler`
* `IBrowser.Mouse.Pressed.Handler`
* `IBrowser.Mouse.Released.Handler`
* `IBrowser.Mouse.Moved.Handler`
* `IBrowser.Mouse.WheelMoved.Handler`
* `IBrowser.Keyboard.KeyPressed.Handler`
* `IBrowser.Keyboard.KeyTyped.Handler`
* `IBrowser.Keyboard.KeyReleased.Handler`
* `IBrowser.Touch.Started.Handler`
* `IBrowser.Touch.Canceled.Handler`
* `IBrowser.Touch.Ended.Handler`
* `IBrowser.Touch.Moved.Handler`


The following code sample demonstrates how to suppress mouse wheel events:


**C#**
```csharp
browser.Mouse.WheelMoved.Handler = 
    new Handler<IMouseWheelMovedEventArgs, InputEventResponse>(e =>
    {
        return InputEventResponse.Suppress;
    });
```

**VB**
```vb
browser.Mouse.WheelMoved.Handler = 
    New Handler(Of IMouseWheelMovedEventArgs, InputEventResponse)(Function(e)
        Return InputEventResponse.Suppress
    End Function)
```



You can use these handlers to get the notifications about the mouse and keyboard events to implement hotkeys in your application. You can also suppress the default shortcuts such as `Ctrl+C`. See the code sample below: 


**C#**
```csharp
browser.Keyboard.KeyPressed.Handler = 
    new Handler<IKeyPressedEventArgs, InputEventResponse>(e =>
    {
        bool keyCodeC = e.VirtualKey == KeyCode.VkC;
        bool controlDown = e.Modifiers.ControlDown;
        if (controlDown && keyCodeC) 
        {
            return InputEventResponse.Suppress;
        }
        return InputEventResponse.Proceed;
    });
```

**VB**
```vb
browser.Keyboard.KeyPressed.Handler = 
    New Handler(Of IKeyPressedEventArgs, InputEventResponse)(Function(e)
        Dim keyCodeC As Boolean = e.VirtualKey = KeyCode.VkC
        Dim controlDown As Boolean = e.Modifiers.ControlDown
        If controlDown AndAlso keyCodeC Then
            Return InputEventResponse.Suppress
        End If
        Return InputEventResponse.Proceed
    End Function)
```



### Simulating user input

DotNetBrowser lets you simulate mouse and keyboard input. Simulation is available in both off-screen and hardware-accelerated rendering modes for WPF, Windows Forms, WinUI 3, and Avalonia UI.

You can simulate input by raising mouse and keyboard events. For example, here is how to simulate typing:


**C#**

```csharp
private static void SimulateKey(IKeyboard keyboard, KeyCode key, string keyChar,
                                KeyModifiers modifiers = null)
{
    modifiers = modifiers ?? new KeyModifiers();
    KeyPressedEventArgs keyDownEventArgs = new KeyPressedEventArgs
    {
        KeyChar = keyChar,
        VirtualKey = key,
        Modifiers = modifiers
    };

    KeyTypedEventArgs keyPressEventArgs = new KeyTypedEventArgs
    {
        KeyChar = keyChar,
        VirtualKey = key,
        Modifiers = modifiers
    };
    KeyReleasedEventArgs keyUpEventArgs = new KeyReleasedEventArgs
    {
        VirtualKey = key,
        Modifiers = modifiers
    };

    keyboard.KeyPressed.Raise(keyDownEventArgs);
    keyboard.KeyTyped.Raise(keyPressEventArgs);
    keyboard.KeyReleased.Raise(keyUpEventArgs);
}
```

**VB**

```vb
Private Shared Sub SimulateKey(keyboard As IKeyboard, key As KeyCode, keyChar As String,
                               Optional modifiers As KeyModifiers = Nothing)
    modifiers = If(modifiers, New KeyModifiers())
    Dim keyPressedEventArgs = New KeyPressedEventArgs With {
        .KeyChar = keyChar,
        .VirtualKey = key,
        .Modifiers = modifiers
    }

    Dim keyTypedEventArgs = New KeyTypedEventArgs With {
        .KeyChar = keyChar,
        .VirtualKey = key,
        .Modifiers = modifiers
    }
    
    Dim keyReleasedEventArgs = New KeyReleasedEventArgs With {
        .VirtualKey = key,
        .Modifiers = modifiers
    }

    keyboard.KeyPressed.Raise(keyPressedEventArgs)
    keyboard.KeyTyped.Raise(keyTypedEventArgs)
    keyboard.KeyReleased.Raise(keyReleasedEventArgs)
End Sub
```




**C#**

```csharp
IKeyboard keyboard = browser.Keyboard;
SimulateKey(keyboard, KeyCode.VkH, "H");
SimulateKey(keyboard, KeyCode.VkE, "e");
SimulateKey(keyboard, KeyCode.VkL, "l");
SimulateKey(keyboard, KeyCode.VkL, "l");
SimulateKey(keyboard, KeyCode.VkO, "o");
SimulateKey(keyboard, KeyCode.Space, " ");
// Simulate input of some non-letter characters.
SimulateKey(keyboard, KeyCode.Vk5, "%", new KeyModifiers {ShiftDown = true});
SimulateKey(keyboard, KeyCode.Vk2, "@", new KeyModifiers {ShiftDown = true});
```

**VB**

```vb
Dim keyboard As IKeyboard = browser.Keyboard
SimulateKey(keyboard, KeyCode.VkH, "H")
SimulateKey(keyboard, KeyCode.VkE, "e")
SimulateKey(keyboard, KeyCode.VkL, "l")
SimulateKey(keyboard, KeyCode.VkL, "l")
SimulateKey(keyboard, KeyCode.VkO, "o")
SimulateKey(keyboard, KeyCode.Space, " ")
' Simulate input of some non-letter characters.
SimulateKey(keyboard, KeyCode.Vk5, "%",
            New KeyModifiers() With {.ShiftDown = True})
SimulateKey(keyboard, KeyCode.Vk2, "@",
            New KeyModifiers() With {.ShiftDown = True})
```



The complete examples are available in our repository:

WinForms ([C#](https://github.com/TeamDev-IP/DotNetBrowser-Examples/blob/master/csharp/winforms/KeyboardEventSimulation), [VB.NET](https://github.com/TeamDev-IP/DotNetBrowser-Examples/blob/master/vbnet/winforms/KeyboardEventSimulation))<br>
WPF ([C#](https://github.com/TeamDev-IP/DotNetBrowser-Examples/blob/master/csharp/wpf/KeyboardEventSimulation), [VB.NET](https://github.com/TeamDev-IP/DotNetBrowser-Examples/blob/master/vbnet/wpf/KeyboardEventSimulation))<br>
Avalonia UI ([C#](https://github.com/TeamDev-IP/DotNetBrowser-Examples/blob/master/csharp/avalonia/KeyboardEventSimulation))

You can simulate the mouse click by raising `IMouse.Moved`, `IMouse.Pressed`, and `IMouse.Released` events in a sequence. For example, here is how to simulate a single click:


**C#**
```csharp
IMouse mouse = browser.Mouse;
MouseButton mouseButton = MouseButton.Left;
Point location = new Point(10, 10);

MouseMovedEventArgs moveEvent = new MouseMovedEventArgs
{
    Location = location
};

MousePressedEventArgs pressEvent = new MousePressedEventArgs
{
    Location = location,
    Button = mouseButton,
    ClickCount = 1
};

MouseReleasedEventArgs releaseEvent = new MouseReleasedEventArgs
{
    Button = mouseButton,
    ClickCount = 1,
    Location = location
};

mouse.Moved.Raise(moveEvent);
Thread.Sleep(200);
mouse.Pressed.Raise(pressEvent);
Thread.Sleep(200);
mouse.Released.Raise(releaseEvent);
```

**VB**
```vb
Dim mouse As IMouse = browser.Mouse
Dim mouseButton As MouseButton = MouseButton.Left
Dim location As New Point(10, 10)

Dim moveEvent As New MouseMovedEventArgs With {.Location = location}

Dim pressEvent As New MousePressedEventArgs With {
    .Location = location,
    .Button = mouseButton,
    .ClickCount = 1
}

Dim releaseEvent As New MouseReleasedEventArgs With {
    .Button = mouseButton,
    .ClickCount = 1,
    .Location = location
}

mouse.Moved.Raise(moveEvent)
Thread.Sleep(200)
mouse.Pressed.Raise(pressEvent)
Thread.Sleep(200)
mouse.Released.Raise(releaseEvent)
```



For the simplest cases, the `SimulateClick()` extension method of `IMouse` from the `DotNetBrowser.Input.Mouse` namespace raises these events in one call, at a point or at the center of an element. It doesn't let you control the timing or the point inside an element. For that, raise the events yourself. On a scaled display, the coordinates may need to be scaled. See [Mouse coordinates and display scaling](#mouse-coordinates-and-display-scaling).

To simulate a click on an element without mouse input, call `IElement.Click()`. See [Simulating click](https://teamdev.com/dotnetbrowser/docs/guides/gs/dom/#simulating-click) for how it differs from a mouse click.

### Mouse coordinates and display scaling

The units of `Location` in the mouse events that you raise depend on how you show the browser:

* With a `BrowserView` in WPF, WinUI 3, or Avalonia UI, `Location` is in the same units as `IBrowser.Size`. At 100% page zoom, you can pass the coordinates of an element in the main frame from [`IElement.BoundingClientRect`](https://teamdev.com/dotnetbrowser/docs/guides/gs/dom/#element-bounds) as they are.
* With a `BrowserView` in Windows Forms, `Location` is in physical pixels, the same units as the bitmap of the page.
* Without a `BrowserView`, in the [off-screen rendering mode](https://teamdev.com/dotnetbrowser/docs/guides/gs/engine/#off-screen-mode) with `IOffScreenRenderProvider.PaintHandler` set, `Location` is in physical pixels too, starting from the first frame. Set the handler even if you don't need the frames: without it, the units differ by operating system.

At 100% display scaling, physical pixels and the units of `IBrowser.Size` are the same. At 150% scaling, the scale factor is 1.5, and a click that you raise at (200, 150) in Windows Forms lands at (133, 100) on the page instead. Without a `BrowserView` on a Mac with a Retina display, the scale factor is 2, so the same click lands at (100, 75).

In Windows Forms and without a `BrowserView`, multiply the coordinates by the display scale factor.

Here is how to click the center of `element`, an `IElement` in the main frame, where `scaleFactor` is the scale factor as a `double` (see below). For an element inside an iframe, the bounds are relative to that iframe, not to the page. See [Elements in iframes](https://teamdev.com/dotnetbrowser/docs/guides/gs/dom/#elements-in-iframes). The code assumes 100% page zoom:


**C#**
```csharp
var center = element.BoundingClientRect.Center();
var location = new DotNetBrowser.Geometry.Point(
    (int)Math.Round(center.X * scaleFactor),
    (int)Math.Round(center.Y * scaleFactor));
browser.Mouse.SimulateClick(MouseButton.Left, location);
```

**VB**
```vb
Dim center = element.BoundingClientRect.Center()
Dim location As New DotNetBrowser.Geometry.Point(
    CInt(Math.Round(center.X * scaleFactor)),
    CInt(Math.Round(center.Y * scaleFactor)))
browser.Mouse.SimulateClick(MouseButton.Left, location)
```



`DotNetBrowser.Geometry.Point` is spelled out because `System.Drawing`, which Windows Forms code usually imports, also has a `Point`.

**Important**
Currently, the `SimulateClick()` overload that takes an `IElement` clicks the center of its `BoundingClientRect` without applying the scale factor. In Windows Forms and without a `BrowserView`, the click can miss the element on a scaled display, so pass the point from the code above instead.


To get the scale factor:

* In Windows Forms, use `browserView.DeviceDpi / 96.0`, where `browserView` is the `BrowserView`. In C#, `DeviceDpi` is an `int`, so `/ 96` is an integer division and gives 1 at 150% scaling. On .NET Framework, `DeviceDpi` requires version 4.7 or later.
* Without a `BrowserView`, in the off-screen rendering mode, read `PaintParameters.ScaleFactor` in the paint handler. `PaintParameters` is from the `DotNetBrowser.Browser.Widgets.Handlers` namespace. On Windows, in a process that isn't [DPI-aware](https://teamdev.com/dotnetbrowser/docs/guides/requirements/#hidpi-monitors), such as a console app by default, the scale factor is always 1. The handler receives the scale factor with the first frame, so set the handler and call `Show()` before you load the page, and use the value after the page loads:


**C#**
```csharp
double scaleFactor = 1;
var renderProvider = (IOffScreenRenderProvider)browser;
renderProvider.PaintHandler =
    new Handler<PaintParameters>(p => scaleFactor = p.ScaleFactor);
renderProvider.Show();
```

**VB**
```vb
Dim scaleFactor As Double = 1
Dim renderProvider = CType(browser, IOffScreenRenderProvider)
renderProvider.PaintHandler =
    New Handler(Of PaintParameters)(Sub(p) scaleFactor = p.ScaleFactor)
renderProvider.Show()
```



Assigning `PaintHandler` replaces any handler that you already set. If your app has its own paint handler, read `ScaleFactor` there.

## WebRTC screen sharing

Screen sharing is described in the
[Media guide](https://teamdev.com/dotnetbrowser/docs/guides/gs/media/#screen-sharing).

## Drag and Drop

Since DotNetBrowser 2.3, it is possible to intercept the drag enter and drop events on the web page in the hardware-accelerated rendering mode. For this purpose, you need to use the `EnterDragHandler` and `DropHandler`. For example:


**C#**

```csharp
browser.DragAndDrop.EnterDragHandler =
    new Handler<EnterDragParameters>(OnDragEnter);
browser.DragAndDrop.DropHandler = new Handler<DropParameters>(OnDrop);
```

**VB**

```vb
browser.DragAndDrop.EnterDragHandler =
    New Handler(Of EnterDragParameters)(AddressOf OnDragEnter)
browser.DragAndDrop.DropHandler = New Handler(Of DropParameters)(AddressOf OnDrop)
```




**C#**
```csharp
private void OnDragEnter(EnterDragParameters arg)
{
    if (arg.Event.DropData != null)
    {
        //Write file names to debug output.
        foreach (IFileValue file in arg.Event.DropData.Files)
        {
            Debug.WriteLine($"OnDragEnter: File = {file?.FileName}");
        }
    }
}

private void OnDrop(DropParameters arg)
{
    if (arg.Event.DropData != null)
    {
        //Write file names to debug output.
        foreach (IFileValue file in arg.Event.DropData.Files)
        {
            Debug.WriteLine($"OnDrop: File = {file?.FileName}");
        }
    }
}
```

**VB**
```vb
Private Sub OnDragEnter(arg As EnterDragParameters)
    If arg.Event.DropData IsNot Nothing Then
        ' Write file names to debug output.
        For Each file As IFileValue In arg.Event.DropData.Files
            Debug.WriteLine($"OnDragEnter: File = {file?.FileName}")
        Next file
    End If
End Sub

Private Sub OnDrop(arg As DropParameters)
    If arg.Event.DropData IsNot Nothing Then
        ' Write file names to debug output.
        For Each file As IFileValue In arg.Event.DropData.Files
            Debug.WriteLine($"OnDrop: File = {file?.FileName}")
        Next file
    End If
End Sub
```



In .NET Framework, it is also possible to work with the `IDataObject` instance in the scope of these handlers to receive and process the Windows-specific representation of the dragged and dropped data. This functionality becomes available when the `--enable-com-in-drag-drop` [Chromium switch](https://teamdev.com/dotnetbrowser/docs/guides/gs/engine/#chromium-switches) is specified. For example:


**C#**

```csharp
private void OnDragEnter(EnterDragParameters arg)
{
    LogData(arg.Event.DropData, nameof(OnDragEnter));
    Debug.WriteLine($"Data is null? {(arg.Event.DataObject == null)}");

    System.Runtime.InteropServices.ComTypes.IDataObject dataObject =
        arg.Event.DataObject;
    if (dataObject != null)
    {
        // Process data in IDataObject
        ExtractData(nameof(OnDragEnter), new DataObject(dataObject));
    }
}

private void OnDrop(DropParameters arg)
{
    LogData(arg.Event.DropData, nameof(OnDrop));
    Debug.WriteLine($"Data is null? {(arg.Event.DataObject == null)}");

    System.Runtime.InteropServices.ComTypes.IDataObject dataObject =
        arg.Event.DataObject;
    if (dataObject != null)
    {
        // Process data in IDataObject
        ExtractData(nameof(OnDrop), new DataObject(dataObject));
    }
}
```

**VB**

```vb
Private Sub OnDragEnter(arg As EnterDragParameters)
    LogData(arg.Event.DropData, NameOf(OnDragEnter))
    Debug.WriteLine($"Data is null? {(arg.Event.DataObject Is Nothing)}")
    Dim dataObject As IDataObject = arg.Event.DataObject

    If dataObject IsNot Nothing Then
        ' Process data in IDataObject.
        ExtractData(NameOf(OnDragEnter), New DataObject(dataObject))
    End If
End Sub

Private Sub OnDrop(arg As DropParameters)
    LogData(arg.Event.DropData, NameOf(OnDrop))
    Debug.WriteLine($"Data is null? {(arg.Event.DataObject Is Nothing)}")
    Dim dataObject As IDataObject = arg.Event.DataObject

    If dataObject IsNot Nothing Then
        ' Process data in IDataObject.
        ExtractData(NameOf(OnDrop), New DataObject(dataObject))
    End If
End Sub
```



For full example, navigate to our repository: [C#](https://github.com/TeamDev-IP/DotNetBrowser-Examples/blob/master/csharp/wpf/DragAndDrop), [VB.NET](https://github.com/TeamDev-IP/DotNetBrowser-Examples/blob/master/vbnet/wpf/DragAndDrop).

**Note**
In the off-screen rendering mode, drag and drop is not supported and is disabled completely.


## Title events

`TitleChanged` event indicates that the title of a document in the main frame has been changed. 

To get notifications when a document’s title change, use the `TitleChanged` listener as shown in the code sample below:


**C#**
```csharp
browser.TitleChanged += delegate (object sender, TitleChangedEventArgs e)
{
    string mainDocumentTitle = e.Title;
};
```

**VB**
```vb
AddHandler browser.TitleChanged, Sub(sender As Object, e As TitleChangedEventArgs)
    Dim mainDocumentTitle As String = e.Title
End Sub
```



## Status events

When the user moves the cursor over a link, Chromium engine displays its URL in the status bar. JavaScript code can change the text in the status bar programmatically using the `window.statusproperty` as well. The DotNetBrowser API provides functionality for getting notifications about status bar text changes.

`StatusChanged` event indicates that the status bar text has been changed.

The code sample below demonstrates how to use this functionality:


**C#**
```csharp
browser.StatusChanged += delegate(object sender, StatusChangedEventArgs e)
{
    string statusText = e.Text;
};
```

**VB**
```vb
AddHandler browser.StatusChanged, Sub(sender As Object, e As StatusChangedEventArgs)
    Dim statusText As String = e.Text
End Sub
```



## Render process termination event

Each `IBrowser` instance is bound to a separate native process where the web page is rendered. By default, Chromium creates a render process for each instance of a website the user visits. This ensures that pages from different websites are rendered independently, and separate visits to the same website are also isolated from each other. Thus, failures (for example, renderer crashes) or heavy resource usage in one instance of a site does not affect the rest of the browser. 

Sometimes this process can terminate unexpectedly. To receive notifications about render process termination, you can subscribe to the `IBrowser.RenderProcessTerminated` event. The `RenderProcessTerminatedEventArgs.ExitCode` value can be used to determine whether this is an expected process termination or a failure.

When you receive a notification about the unexpected render process termination, you can display a "sad" icon like Google Chrome does, for example, to inform the user about this particular instance crash.

If you refresh or load the same or another URL after the crash, the rendering process and the `IBrowser` instance is restored:


**C#**
```csharp
browser.RenderProcessTerminated += (sender, e) =>
{
    int exitCode = e.ExitCode;
    if (exitCode != 0)
    {
        // Render process terminated unexpectedly.
    }
};
```

**VB**
```vb
AddHandler browser.RenderProcessTerminated, Sub(sender, e)
    Dim exitCode As Integer = e.ExitCode
    If exitCode <> 0 Then
        ' Render process terminated unexpectedly.
    End If
End Sub
```



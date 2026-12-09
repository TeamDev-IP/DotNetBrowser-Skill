
# DOM

**Lead**
This guide describes how to access a DOM document, find elements, modify a DOM structure, simulate user input, and so on.


## Overview

Each web page loaded in a `IBrowser` has a main `IFrame`. The `IFrame` itself may have child frames. For example, when a web page has multiple `IFRAME` objects, use the `IFrame` class to access DOM and JavaScript.

## Accessing a document

Every `IFrame` has a DOM `IDocument`. To access the `IDocument`, use the `IFrame.Document` property:


**C#**
```csharp
IDocument document = frame.Document;
```

**VB**
```vb
Dim document As IDocument = frame.Document
```



## Finding elements

A search covers one document. It doesn't reach the documents of iframes or the content of shadow roots; see [Elements in iframes](#elements-in-iframes) and [Shadow DOM](#shadow-dom). If a search finds nothing for an element that a script adds to the page, the script may not have added it yet; see [Waiting for page content](https://teamdev.com/dotnetbrowser/docs/guides/gs/navigation/#waiting-for-page-content).

You can find HTML elements inside an element by different conditions. The code sample below demonstrates how to find all `DIV` elements inside the document element:


**C#**
```csharp
IElement documentElement = document.DocumentElement;
IEnumerable<IElement> elements = documentElement?.GetElementsByTagName("div"); 
```

**VB**
```vb
Dim documentElement As IElement = document.DocumentElement
Dim elements As IEnumerable(Of IElement) = documentElement?.GetElementsByTagName("div")
```



If you need to find only the first HTML element, use the following approach:


**C#**
```csharp
documentElement.GetElementByTagName("div");
```

**VB**
```vb
documentElement.GetElementByTagName("div")
```



Here are the examples of searching for HTML elements by different conditions:


**C#**
```csharp
documentElement.GetElementById("<id>");
documentElement.GetElementsByName("<attr-name>");
documentElement.GetElementsByTagName("<tag-name>");
documentElement.GetElementsByClassName("<attr-class>");
```

**VB**
```vb
documentElement.GetElementById("<id>")
documentElement.GetElementsByName("<attr-name>")
documentElement.GetElementsByTagName("<tag-name>")
documentElement.GetElementsByClassName("<attr-class>")
```



### XPath

DotNetBrowser DOM API allows evaluating XPath expressions using `INode.Evaluate(string expression)`. You can evaluate an XPath expression in the scope of a specified `INode` using the following code sample:


**C#**
```csharp
IXPathResult result = node.Evaluate("count(//div)");
```

**VB**
```vb
Dim result As IXPathResult = node.Evaluate("count(//div)")
```



The evaluation result is stored in the `IXPathResult` object. Make sure that the result contains the expected value type, for example, `Number`, `Boolean`, `String`, and extract the value itself:


**C#**
```csharp
if (result.Type == XPathResultType.Number) {
    double? number = result.Numeric;
}
```

**VB**
```vb
If result.Type = XPathResultType.Number Then
    Dim number? As Double = result.Numeric
End If
```



To get the nodes that an expression finds, pass the result type to `Evaluate()` and read the property for that type:

* `FirstOrderedNode` or `AnyUnorderedNode`: `Node` returns the first matching node in document order (`FirstOrderedNode`) or any matching node (`AnyUnorderedNode`), or `null` when nothing matches.
* `OrderedNodeSnapshot` or `UnorderedNodeSnapshot`: `NodesSnapshot` returns all matching nodes.
* `OrderedNodeIterator` or `UnorderedNodeIterator`: `Iterator` returns the matching nodes one by one as you go through it.

Reading the property of another type throws `XPathException`. Without a type, `Evaluate()` uses `XPathResultType.Any`, and the expression decides the type. For an expression that selects nodes, the result type is `UnorderedNodeIterator`, so `Node` and `NodesSnapshot` throw.

These properties return the nodes as `INode`. To use the members of an element, such as `Attributes`, cast the node to `IElement`. For example, the following code finds a link by its text. `normalize-space()` removes the spaces and line breaks around the text and replaces each sequence of them inside the text with a single space before comparing:


**C#**
```csharp
IXPathResult result = document.Evaluate("//a[normalize-space()='Next']",
    XPathResultType.FirstOrderedNode);
IElement link = result.Node as IElement;
string href = link?.Attributes["href"];
```

**VB**
```vb
Dim result As IXPathResult = document.Evaluate("//a[normalize-space()='Next']",
    XPathResultType.FirstOrderedNode)
Dim link As IElement = TryCast(result.Node, IElement)
Dim href As String = link?.Attributes("href")
```



Prefer a snapshot to an iterator. You can go through an iterator only once, and it stops returning nodes when the document changes, for example, when a script on the page adds an element. A snapshot keeps the nodes that it found:


**C#**
```csharp
IXPathResult links = document.Evaluate("//a[@href]",
    XPathResultType.OrderedNodeSnapshot);
try
{
    foreach (INode node in links.NodesSnapshot)
    {
        var link = (IElement)node;
        Console.WriteLine($"{link.InnerText}: {link.Attributes["href"]}");
    }
}
catch (XPathException)
{
    // Nothing matches (4.5.1 and earlier). See the note below.
}
```

**VB**
```vb
Dim links As IXPathResult = document.Evaluate("//a[@href]",
    XPathResultType.OrderedNodeSnapshot)
Try
    For Each node As INode In links.NodesSnapshot
        Dim link = DirectCast(node, IElement)
        Console.WriteLine($"{link.InnerText}: {link.Attributes("href")}")
    Next
Catch ex As XPathException
    ' Nothing matches (4.5.1 and earlier). See the note below.
End Try
```



**Important**
In DotNetBrowser 4.5.1 and earlier, when nothing matches, `NodesSnapshot` throws `XPathException` instead of returning an empty collection.


### Query selector

To find the elements that match a specified selector, for example, `#root`, use the following code:


**C#**
```csharp
IEnumerable<IElement> elements = element.GetElementsByCssSelector("#root");
```

**VB**
```vb
Dim elements As IEnumerable(Of IElement) = element.GetElementsByCssSelector("#root")
```



### Focused element
To find the currently focused element on the web page, use the `IDocument.FocusedElement` property:


**C#**
```csharp
IElement focusedElement = document.FocusedElement;
```

**VB**
```vb
Dim focusedElement As IElement = document.FocusedElement
```



### Node at point

To find the `INode` at a specific point, for example, 100x150, on the web page, use the following approach:


**C#**
```csharp
PointInspection inspection = frame.Inspect(new Point(100, 150));
INode node = inspection.Node;
```

**VB**
```vb
Dim inspection As PointInspection = frame.Inspect(New Point(100, 150))
Dim node As INode = inspection.Node
```



## Working with elements

### Reading content

To read the content of an element, use the following `IElement` properties:

* `InnerText` returns the text as the page shows it: without hidden elements and with the spaces collapsed. If the element itself isn't rendered, for example, it is inside a `display: none` element, `InnerText` returns the same text as `TextContent`.
* `TextContent` returns all text of the element and its descendants, including hidden elements and the code of `<script>` elements, with the spaces as in the HTML source.
* `InnerHtml` returns the HTML inside the element.
* `OuterHtml` returns the HTML of the element, including its own tag.

For example, for the following element:

```html
<p id="note">Hi, <b>you</b>!<span style="display: none">Draft</span></p>
```

the properties return:


**C#**
```csharp
IElement note = document.GetElementById("note");
string text = note.InnerText;       // Hi, you!
string allText = note.TextContent;  // Hi, you!Draft
string html = note.InnerHtml;       // Hi, <b>you</b>!<span ...>Draft</span>
string outerHtml = note.OuterHtml;  // <p id="note">...</p>
```

**VB**
```vb
Dim note As IElement = document.GetElementById("note")
Dim text As String = note.InnerText      ' Hi, you!
Dim allText As String = note.TextContent ' Hi, you!Draft
Dim html As String = note.InnerHtml      ' Hi, <b>you</b>!<span ...>Draft</span>
Dim outerHtml As String = note.OuterHtml ' <p id="note">...</p>
```



To get the HTML of a whole frame, use `IFrame.Html`. See [Accessing HTML](https://teamdev.com/dotnetbrowser/docs/guides/gs/content/#accessing-html) in the Content guide.

### An element's own text

`InnerText` and `TextContent` include the text of child elements. When a value sits next to a label in the same element, read only the text nodes of the element. `Children` returns all child nodes, including text nodes, and `NodeValue` returns the text of a text node. For example, for the following element:

```html
<div id="price"><span>Price:</span> 42 USD</div>
```

the code below returns only the price:


**C#**
```csharp
IElement price = document.GetElementById("price");
string value = string.Concat(price.Children
        .Where(n => n.Type == NodeType.TextNode)
        .Select(n => n.NodeValue))
    .Trim(); // 42 USD
```

**VB**
```vb
Dim price As IElement = document.GetElementById("price")
Dim value As String = String.Concat(price.Children _
        .Where(Function(n) n.Type = NodeType.TextNode) _
        .Select(Function(n) n.NodeValue)) _
    .Trim() ' 42 USD
```



### Reading a table

To read a table into objects, go through its rows and read the text of the cells. For example, for the following table:

```html
<table id="stock">
  <tr><th>Product</th><th>Quantity</th></tr>
  <tr><td>Apple</td><td>3</td></tr>
  <tr><td>Pear</td><td>5</td></tr>
</table>
```

the code below creates a `StockItem` for each row. The header row has `<th>` cells and no `<td>` cells, so the code skips it:


**C#**
```csharp
var items = new List<StockItem>();
IElement table = document.GetElementById("stock");
foreach (IElement row in table.GetElementsByTagName("tr"))
{
    List<IElement> cells = row.GetElementsByTagName("td").ToList();
    // Skip the header row and the rows with fewer than two cells.
    if (cells.Count < 2)
    {
        continue;
    }

    items.Add(new StockItem
    {
        Product = cells[0].InnerText,
        Quantity = int.Parse(cells[1].InnerText)
    });
}
```

**VB**
```vb
Dim items As New List(Of StockItem)()
Dim table As IElement = document.GetElementById("stock")
For Each row As IElement In table.GetElementsByTagName("tr")
    Dim cells As List(Of IElement) = row.GetElementsByTagName("td").ToList()
    ' Skip the header row and the rows with fewer than two cells.
    If cells.Count < 2 Then
        Continue For
    End If

    items.Add(New StockItem With {
        .Product = cells(0).InnerText,
        .Quantity = Integer.Parse(cells(1).InnerText)
    })
Next
```



The `StockItem` class may look like this:


**C#**
```csharp
public class StockItem
{
    public string Product { get; set; }
    public int Quantity { get; set; }
}
```

**VB**
```vb
Public Class StockItem
    Public Property Product As String
    Public Property Quantity As Integer
End Class
```



For an end-to-end example that reads data from a page, see [How to monitor product prices and stock with C# and DotNetBrowser][blog-price-monitor].

### Element bounds

You can get bounds of the `IElement` with the position relative to the top-left of the viewport of the current `IDocument` as follows:


**C#**
```csharp
Rectangle rect = element.BoundingClientRect;
```

**VB**
```vb
Dim rect As Rectangle = element.BoundingClientRect
```



**Note**
This method returns an empty `Rectangle` when the element has a `hidden` attribute or the CSS style of the element contains `display: none;` statement.


### Element attributes

The `IElement` class provides methods that allow you to get, add, remove, or modify the HTML element attributes. The code sample below demonstrates how to get all the attributes of the element and print their names and values:


**C#**
```csharp
foreach (KeyValuePair<string, string> attr in element.Attributes)
{
    Console.WriteLine($"{attr.Key}: {attr.Value}");
}
```

**VB**
```vb
For Each attr As KeyValuePair(Of String, String) In element.Attributes
    Console.WriteLine($"{attr.Key}: {attr.Value}")
Next
```



The code sample below demonstrates how to add/modify an element attribute:


**C#**
```csharp
element.Attributes["attrName"] = "attrValue";
```

**VB**
```vb
element.Attributes("attrName") = "attrValue"
```



### Creating Elements

The DOM API allows modifying the document DOM structure. The following example demonstrates how to create and insert `<p>` element with some text:


**C#**
```csharp
// Create a new paragraph element.
IElement paragraph = document.CreateElement("p");
// Create a text node with the given text.
INode text = document.CreateTextNode("Text");
// Insert the text node into the paragraph element.
if (paragraph.Children.Append(text)) {
    // Insert the paragraph element into the required element.
    bool success = element.Children.Append(paragraph);
}
```

**VB**
```vb
' Create a new paragraph element.
Dim paragraph As IElement = document.CreateElement("p")
' Create a text node with the given text.
Dim text As INode = document.CreateTextNode("Text")
' Insert the text node into the paragraph element.
If paragraph.Children.Append(text) Then
    ' Insert the paragraph element into the required element.
    Dim success As Boolean = element.Children.Append(paragraph)
End If
```



## Elements in iframes

Each iframe has its own `IFrame` and `IDocument`. To find an element in an iframe, get the frame and search its document. This works for iframes from other origins too.

`IBrowser.AllFrames` returns all frames of the page: the main frame and all iframes, including nested ones. `IFrame.Children` returns the child frames of a frame. To find a frame, compare `IFrame.Name` with the `name` attribute of its `<iframe>` element. For an `<iframe>` without the `name` attribute, `Name` is an empty string:


**C#**
```csharp
IFrame report = browser.AllFrames
                       .FirstOrDefault(f => f.Name == "report");
IElement total = report?.Document?.GetElementById("total");
```

**VB**
```vb
Dim report As IFrame = browser.AllFrames _
    .FirstOrDefault(Function(f) f.Name = "report")
Dim total As IElement = report?.Document?.GetElementById("total")
```



To get the document of an `<iframe>` element, cast the element to `IFrameElement` and read `ContentDocument`. This also works for iframes without a name. It returns the current document of the iframe, or `null` when there is none, for example, after the page removes the iframe:


**C#**
```csharp
var iframe = document.GetElementByCssSelector("iframe[name='report']")
    as IFrameElement;
IDocument reportDocument = iframe?.ContentDocument;
string title = reportDocument?.GetElementByTagName("title")?.InnerText;
```

**VB**
```vb
Dim iframe = TryCast(document.GetElementByCssSelector("iframe[name='report']"),
    IFrameElement)
Dim reportDocument As IDocument = iframe?.ContentDocument
Dim title As String = reportDocument?.GetElementByTagName("title")?.InnerText
```



`IDocument` has no `Title` property, and `IBrowser.Title` returns the title of the main page, so the code above reads the `<title>` element of the iframe.

### When an iframe loads a new page

When an iframe loads a new page, its old `IDocument` and the `IElement` objects from it are disposed, and using them throws `ObjectDisposedException`. Get the document again after the [`FrameLoadFinished`](https://teamdev.com/dotnetbrowser/docs/guides/gs/navigation/#frame-load-finished) event fires for that frame. Use the `IFrame` from the event: the iframe can get a new `IFrame` object, for example, when it loads a page from another site.

Subscribe to the event before the iframe starts loading, so that you don't miss it. The event fires for every page that the iframe loads, including pages that a script on the page loads into it, so also check the address of the loaded page. For example, the following code changes the address of the `report` iframe and waits until it loads:


**C#**
```csharp
var loaded = new TaskCompletionSource<IFrame>();
EventHandler<FrameLoadFinishedEventArgs> onLoaded = (s, e) =>
{
    if (!e.Frame.IsMain && e.Frame.Name == "report"
        && e.ValidatedUrl.EndsWith("/q2.html", StringComparison.Ordinal))
    {
        loaded.TrySetResult(e.Frame);
    }
};

browser.Navigation.FrameLoadFinished += onLoaded;
try
{
    await browser.MainFrame.ExecuteJavaScript(
        "document.getElementsByName('report')[0].src = 'q2.html'");

    TimeSpan timeout = TimeSpan.FromSeconds(30);
    if (await Task.WhenAny(loaded.Task, Task.Delay(timeout)) == loaded.Task)
    {
        IFrame report = await loaded.Task;
        string title = report.Document?.GetElementByTagName("title")
                             ?.InnerText;
    }
    else
    {
        // The iframe did not load in time.
    }
}
finally
{
    browser.Navigation.FrameLoadFinished -= onLoaded;
}
```

**VB**
```vb
Dim loaded As New TaskCompletionSource(Of IFrame)()
Dim onLoaded As EventHandler(Of FrameLoadFinishedEventArgs) =
    Sub(s, e)
        If Not e.Frame.IsMain AndAlso e.Frame.Name = "report" AndAlso
           e.ValidatedUrl.EndsWith("/q2.html", StringComparison.Ordinal) Then
            loaded.TrySetResult(e.Frame)
        End If
    End Sub

AddHandler browser.Navigation.FrameLoadFinished, onLoaded
Try
    Await browser.MainFrame.ExecuteJavaScript(
        "document.getElementsByName('report')[0].src = 'q2.html'")

    Dim timeout As TimeSpan = TimeSpan.FromSeconds(30)
    Dim first As Task = Await Task.WhenAny(loaded.Task, Task.Delay(timeout))
    If first Is loaded.Task Then
        Dim report As IFrame = Await loaded.Task
        Dim title As String =
            report.Document?.GetElementByTagName("title")?.InnerText
    Else
        ' The iframe did not load in time.
    End If
Finally
    RemoveHandler browser.Navigation.FrameLoadFinished, onLoaded
End Try
```



The event also fires when the server answers with an error, such as 404. The frame then holds the server's response, which can be empty, at the same address. To detect this, check `ResponseCode` in the `NavigationFinished` event for this frame, as in [Tracking the navigation status](https://teamdev.com/dotnetbrowser/docs/guides/gs/navigation/#tracking-the-navigation-status), or check the content that you expect.

## Shadow DOM

A web component can keep its elements in a shadow root: a separate tree attached to an element of the page, the host element. A search in a document doesn't reach the elements under a shadow root, and the `InnerHtml` and `Children` of the host element don't include them. The DOM API has no members for shadow DOM, but you can read the `shadowRoot` property of the host element through [`IJsObject`](https://teamdev.com/dotnetbrowser/docs/guides/gs/javascript/#dom-wrappers) and search inside the root:


**C#**
```csharp
var host = document.GetElementById("player") as IJsObject;
INode shadowRoot = host?.Properties["shadowRoot"] as INode;
IElement button = shadowRoot?.GetElementByCssSelector(".play");
```

**VB**
```vb
Dim host = TryCast(document.GetElementById("player"), IJsObject)
Dim shadowRoot As INode = TryCast(host?.Properties("shadowRoot"), INode)
Dim button As IElement = shadowRoot?.GetElementByCssSelector(".play")
```



The search methods, such as `GetElementByCssSelector()` and `GetElementsByTagName()`, work on the root. `Evaluate()` throws `XPathException` on the root itself, but works on the elements inside it.

The root has no `InnerHtml`. To get the HTML under it, use JavaScript:


**C#**
```csharp
string html = await browser.MainFrame.ExecuteJavaScript<string>(
    "document.getElementById('player').shadowRoot.innerHTML");
```

**VB**
```vb
Dim html As String = Await browser.MainFrame.ExecuteJavaScript(Of String)(
    "document.getElementById('player').shadowRoot.innerHTML")
```



For a closed shadow root, created with `mode: 'closed'`, `shadowRoot` is `null` both through `IJsObject` and in JavaScript, so you can't reach its content this way.

## DOM events

Each `INode` implements the `IEventTarget` interface that provides methods for registering DOM events. You can register DOM listener to receive DOM events such as `click`, `mousedown`, `mouseup`, `keydown`, `load`, `error`, and others.

The following code sample demonstrates how to register a `click` event listener for an HTML document element:


**C#**
```csharp
document.DocumentElement.Events.Click += (sender, e) => {
    // Mouse click event has been received.
};
```

**VB**
```vb
AddHandler document.DocumentElement.Events.Click, Sub(sender, e)
    ' Mouse click event has been received.
End Sub
```



DotNetBrowser also allows you to listen to the custom DOM event types. The following code sample demonstrates how to listen to `MyEvent` DOM Events:


**C#**
```csharp
// Create a custom DOM event type.
EventType eventType = new EventType("MyEvent");
element.Events[eventType] += (sender, e) => {
    // Custom event has been received.
};
```

**VB**
```vb
' Create a custom DOM event type.
Dim eventType As New EventType("MyEvent")
AddHandler element.Events(eventType).EventReceived, Sub(sender, e)
    ' Custom event has been received.
End Sub
```



## Automation

DotNetBrowser DOM API provides everything you need to automate the web form filling. This section describes how to update the text in the text fields, select a checkbox or a radio button, select one or multiple options in a drop-down list, simulate a click, and so on.

To work with web form controls, use the `IFormControlElement` interface. This interface allows you to check whether the control is enabled and to modify its value. All the form controls such as `INPUT`, `SELECT`, `TEXTAREA`, and others inherit this interface.

### Input

To work with `INPUT` elements, use the `IInputElement` interface. It provides all the required methods to check the input type and set its value.

#### Text, email, and password

To replace the default value of a text, email, or password field with a new value, use the `IInputElement.Value` property.

For example, your web form contains the `<input>` elements with the following types:

```html
<input type="text" id="firstname" placeholder="First Name">
<input type="email" id="email" placeholder="Email Address">
<input type="password" id="password" placeholder="Password">
```

You can set their value using the following approach:


**C#**
```csharp
((IInputElement)documentElement.GetElementById("firstname")).Value = "John";
((IInputElement)documentElement.GetElementById("email")).Value = "me@company.com";
((IInputElement)documentElement.GetElementById("password")).Value = "Jkdl12!";
```

**VB**
```vb
DirectCast(documentElement.GetElementById("firstname"), IInputElement).Value = "John"
DirectCast(documentElement.GetElementById("email"), IInputElement).Value = "me@company.com"
DirectCast(documentElement.GetElementById("password"), IInputElement).Value = "Jkdl12!"
```



#### Check box, radio button

To select a radio button or a check box, use the `IInputElement.Checked` property. For example, your web form contains the `<input>` elements with the following types:

```html
<input type="checkbox" id="checkbox" value="Remember me">
<input type="radio" id="radio" checked>
```

You can select/unselect them using the following approach:


**C#**
```csharp
((IInputElement)documentElement.GetElementById("checkbox")).Checked = true;

((IInputElement)documentElement.GetElementById("radio")).Checked = false;
```

**VB**
```vb
DirectCast(documentElement.GetElementById("checkbox"), IInputElement).Checked = True

DirectCast(documentElement.GetElementById("radio"), IInputElement).Checked = False
```



#### File

The `<input>` elements with `type=file` let the user choose one or more files from their device storage. DotNetBrowser allows to programmatically select a file and update the value of the `<input type=file>` elements.

For example, your web form contains an `<input>` element like:

```html
<input type="file" id="avatar" accept="image/png, image/jpeg" multiple>
```

You can select the required file/files programmatically using the following approach:


**C#**
```csharp
((IInputElement)documentElement.GetElementById("avatar")).Files = new[]{
    "file1.png", 
    "file2.jpeg"};
```

**VB**
```vb
DirectCast(documentElement.GetElementById("avatar"), IInputElement).Files =
{
    "file1.png",
    "file2.jpeg"
}
```



### Text area

You have a `<textarea>` element as shown below:

```html
<textarea id="details"></textarea>
```

Use the following approach to set the text in:


**C#**
```csharp
((ITextAreaElement)documentElement.GetElementById("details")).Value = "Some text...";
```

**VB**
```vb
Dim textElement = DirectCast(documentElement.GetElementById("details"), ITextAreaElement)
textElement.Value = "Some text..."
```



### Select & option

There is a `SELECT` control as follows:

```html
<select id="fruits" multiple>
    <option>Apple</option>
    <option>Orange</option>
    <option>Pineapple</option>
    <option>Banana</option>
</select>
```

You can use the following approach to select a certain item:


**C#**
```csharp
var document = browser.MainFrame.Document;
var optionElements = ((ISelectElement)document.GetElementById("fruits"))
    .Options
    .ToList();

foreach (IOptionElement optionElement in optionElements)
{
    // Check if the necessary item was found.
    if (optionElement.InnerText.Contains("Orange"))
    {
        // Select the necessary item.
        optionElement.Selected = true;
    }
}
```

**VB**
```vb
Dim document = browser.MainFrame.Document
Dim optionElements = DirectCast(document.GetElementById("fruits"), ISelectElement)
    .Options
    .ToList()

For Each optionElement As IOptionElement In optionElements
    ' Check if the necessary item was found.
    If optionElement.InnerText.Contains("Orange") Then
        ' Select the necessary item.
        optionElement.Selected = True
    End If
Next
```



Using this approach, you can select only one required option.

### Simulating click

To simulate a click on an element without mouse input, use the following method:


**C#**
```csharp
element.Click();
```

**VB**
```vb
element.Click()
```



When `Click()` is used with the supported elements, such as an `<input>`, it fires the element's `click` event. This event bubbles up to the elements higher in the document tree and fires their `click` events.

The page doesn't get the `mousedown` and `mouseup` events, and focus doesn't move to the element. The event fires even if the element is hidden, covered by another element, or outside the visible area of the page. To click the element with the mouse as a user does, see [Simulating user input](https://teamdev.com/dotnetbrowser/docs/guides/gs/browser/#simulating-user-input).

### Dispatching events

You can dispatch an `IEvent` at the specified `IEventTarget` using the `IEventTarget.DispatchEvent(IEvent)` method.

The code sample below demonstrates how to dispatch a standard `click` event at the specified element:


**C#**
```csharp
// Client and screen location.
Point location = new Point(10, 10);
// Create MouseEvent with the required options.
MouseEventParameters eventParameters = new MouseEventParameters
{
    Button = 0,
    ClientLocation = location,
    ScreenLocation = location,
    UiEventModifierParameters = new UiEventModifierParameters()
    {
        EventParameters = new EventParameters.Builder()
        {
            Bubbles = true,
            Cancelable = true
        }.Build()
    }
};
IMouseEvent mouseClickEvent = document.CreateMouseEvent(EventType.Click,
    eventParameters);

// Generate a click event on the target element.
element.DispatchEvent(mouseClickEvent);
```

**VB**
```vb
' Client and screen location.
Dim location As New Point(10, 10)
' Create MouseEvent with the required options.
Dim eventParameters As New MouseEventParameters With {
    .Button = 0,
    .ClientLocation = location,
    .ScreenLocation = location,
    .UiEventModifierParameters = New UiEventModifierParameters() With 
    {
        .EventParameters = New EventParameters.Builder() With 
        {
            .Bubbles = True, 
            .Cancelable = True
        }.Build()
    }
}
Dim mouseClickEvent As IMouseEvent = document.CreateMouseEvent(EventType.Click, 
    eventParameters)

' Generate a click event on the target element.
element.DispatchEvent(mouseClickEvent)
```



Using this approach, you can create and dispatch various DOM events. Such events are commonly called **synthetic events** as opposed to the events fired by the `IBrowser` itself.

### Dispatching the "change" event

In DotNetBrowser, DOM events are not automatically dispatched upon updating a value, while some websites may require them. In this case, you need to dispatch these events explicitly to make the website recognize the updates properly. The actual usage of `DispatchEvent` depends on the JavaScript frameworks you are interacting with.

The most common case is dispatching the `change` event after updating the input field to trigger the `onchange` event listener in JavaScript. For example:


**C#**
```csharp
IDocument document = Browser.MainFrame.Document;
IInputElement email = document.GetElementById("email") as IInputElement;
email.Value = "me@example.com";
email.DispatchEvent(document.CreateEvent(EventType.Change, 
    new EventParameters.Builder().Build()));
```

**VB**
```vb
Dim document As IDocument = Browser.MainFrame.Document
Dim email = TryCast(document.GetElementById("email"), IInputElement)
email.Value = "me@example.com"
email.DispatchEvent(document.CreateEvent(EventType.Change,
    (New EventParameters.Builder()).Build()))
```




## Injecting a custom CSS

You can specify custom CSS rules to be applied to every page loaded in the `IBrowser` instance.

You can configure custom CSS by setting the `IBrowser.InjectCssHandler` property. The CSS rules will be applied to the next page loaded in the Browser.


**C#**
```csharp
string hideOverflowCss = "HTML, BODY {overflow:hidden;}";
browser.InjectCssHandler = 
    new Handler<InjectCssParameters, InjectCssResponse>(p =>
    {
        return InjectCssResponse.Inject(hideOverflowCss);
    });
```

**VB**
```vb
Dim hideOverflowCss = "HTML, BODY {overflow:hidden;}"
browser.InjectCssHandler = 
    New Handler(Of InjectCssParameters, InjectCssResponse)(Function(p)
        Return InjectCssResponse.Inject(hideOverflowCss)
    End Function)
```



[blog-price-monitor]: https://teamdev.com/dotnetbrowser/blog/monitor-product-prices/

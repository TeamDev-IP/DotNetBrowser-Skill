
# JavaScript

**Lead**
This guide describes how to access JavaScript on the loaded web page, execute JavaScript code, inject .NET objects to call .NET from JavaScript, and other features.


## Executing JavaScript

DotNetBrowser allows accessing and executing JavaScript code on the loaded web page.

**Note**
To access JavaScript, make sure that the web page is loaded completely and JavaScript is [enabled](https://teamdev.com/dotnetbrowser/docs/guides/gs/content/#javascript).
To learn when the scripts of the page are ready, see
[Injecting JavaScript](#injecting-javascript).


To execute JavaScript code, use the `IFrame.ExecuteJavaScript(string)` method. This method returns a `Task` that can be used to obtain the execution result.
Getting the `Task.Result` property or calling the `Task.Wait()` method blocks the execution of the current thread until the JavaScript execution is completed.
 
By default, the method returns a `Task<object>` that represents the result of the execution. The result is `null` if JavaScript returns `null` or `undefined`.
The generic overload of this method performs a direct cast. If there is a type mismatch, the returned task fails with `InvalidCastException`. If you need to avoid this, use
the non-generic overload in a combination with the safe cast, namely [`as` operator](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/type-testing-and-cast#the-as-operator). 

Choose the type parameter by the [conversion rules](#javascript-to-net). For
example, `ExecuteJavaScript<int>()` fails for a JavaScript number, because
numbers are converted to `double`. If the result can be `null`, use a reference
type or a nullable value type such as `double?`: casting `null` to `double` or
`bool` fails the task with `NullReferenceException`.

`ExecuteJavaScript()` does not report errors thrown by the script. The
non-generic overload returns `null`. The generic overload returns `null` too,
or, for a value type, fails with `NullReferenceException`. To handle a
JavaScript exception in .NET, get the function as `IJsFunction` and call
`Invoke()` or `InvokeAsync()`. If the function throws, `Invoke()` throws
`JsException`, and the task returned by `InvokeAsync()` fails with
`JsException`, so await the task to catch it. See [Functions](#functions) and
[Working with JavaScript functions](#working-with-javascript-functions).

The sample below executes the JavaScript code that returns a title of the `document`:


**C#**
```csharp
string title = frame.ExecuteJavaScript<string>("document.title").Result;
```

**VB**
```vb
Dim title As String = frame.ExecuteJavaScript(Of String)("document.title").Result
```



You can execute any JavaScript code:


**C#**
```csharp
double number = frame.ExecuteJavaScript<double>("123").Result;
bool boolean = frame.ExecuteJavaScript<bool>("true").Result;
string str = frame.ExecuteJavaScript<string>("'Hello'").Result;
IJsObject window = frame.ExecuteJavaScript<IJsObject>("window").Result;
IElement body = frame.ExecuteJavaScript<IElement>("document.body").Result;
BigInteger bigNumber = frame.ExecuteJavaScript<BigInteger>("9007199254740991n").Result;
IJsSymbol symbol = frame.ExecuteJavaScript<IJsSymbol>("Symbol('bacf2f')").Result;
```

**VB**
```vb
Dim number As Double = frame.ExecuteJavaScript(Of Double)("123").Result
Dim [boolean] As Boolean = frame.ExecuteJavaScript(Of Boolean)("true").Result
Dim str As String = frame.ExecuteJavaScript(Of String)("'Hello'").Result
Dim window As IJsObject = frame.ExecuteJavaScript(Of IJsObject)("window").Result
Dim body As IElement = frame.ExecuteJavaScript(Of IElement)("document.body").Result
Dim bigNumber As BigInteger = frame.ExecuteJavaScript(Of BigInteger)("9007199254740991n").Result
Dim symbol As IJsSymbol = frame.ExecuteJavaScript(Of IJsSymbol)("Symbol('bacf2f')").Result
```



The complete example is available in our repository:
[C#](https://github.com/TeamDev-IP/DotNetBrowser-Examples/tree/v4/csharp/console/JavaScript),
[VB](https://github.com/TeamDev-IP/DotNetBrowser-Examples/tree/v4/vbnet/console/JavaScript).

## Injecting JavaScript

You can inject a custom JavaScript code on the web page using the `IBrowser.InjectJsHandler`
property. This handler is intended to inject: 
- a .NET object into JavaScript code; 
- a custom JavaScript code for further execution before any scripts are executed in the particular frame. 

See the code sample below:


**C#**
```csharp
browser.InjectJsHandler = new Handler<InjectJsParameters>(args =>
{
    IJsObject window = args.Frame.ExecuteJavaScript<IJsObject>("window").Result;
    window.Properties["myObject"] = new MyObject();
});
```

**VB**
```vb
browser.InjectJsHandler = New Handler(Of InjectJsParameters)(Sub(args)
    Dim window As IJsObject = args.Frame.ExecuteJavaScript(Of IJsObject)("window").Result
    window.Properties("myObject") = New MyObject()
End Sub)
```



The `MyObject` class may look like this:


**C#**
```csharp
public class MyObject
{
    public string SayHelloTo(string firstName) => "Hello " + firstName + "!";
}
```

**VB**
```vb
Public Class MyObject
    Public Function SayHelloTo(ByVal firstName As String) As String
        Return "Hello " & firstName & "!"
    End Function
End Class
```



When the property is set, you can call methods of the injected .NET object from JavaScript:
```js
window.myObject.SayHelloTo('John');
```

DotNetBrowser calls the handler for every frame of the page, including iframes
from other origins, and again after each navigation, so it may be invoked
several times for the same frame. To inject an object only into the main frame
of your own site, check `args.Frame.IsMain` and the address of the page, as
shown in
[Pages written for the WebBrowser control](#pages-written-for-the-webbrowser-control).
An object that you set outside the handler, for example after the page has
loaded, disappears at the next navigation.

The handler runs before the scripts of the page, so the functions that the page
defines don't exist yet. When the task returned by `LoadUrl()` completes with
`LoadResult.Completed` for a new document, the `load` event of the page has
fired, and its scripts, including `defer` and `async` scripts, have run. For the
other results, see [Navigation
result](docs/guides/gs/navigation/#navigation-result). If the page defines a
function later, for example in a timer callback, let the page call your .NET
object when it is ready. The [Google Maps
tutorial](docs/tutorials/integration/google-maps/) shows this approach.

**Important**
Avoid executing a JavaScript code that modifies the DOM tree of the web page being loaded. You must not use DotNetBrowser DOM API to remove the frame for which this handler is invoked, otherwise the render process crashes.



## Type conversion

JavaScript and .NET work with different primitive types. DotNetBrowser implements an automatic type conversion from JavaScript to .NET types and vice versa.

### JavaScript to .NET

The following rules are used to convert JavaScript into .NET types:

- Numbers are converted to `System.Double`;
- `string` to `System.String`;
- `boolean` to `System.Boolean`;
- `BigInt` to `System.Numerics.BigInteger`;
- `Symbol` is wrapped as `IJsSymbol`;
- `null` and `undefined` to `null`;
- JavaScript `Promise` is wrapped as `IJsPromise`;
- `Array` is wrapped as `IJsArray`;
- `Map` is wrapped as `IJsMap`;
- `Set` is wrapped as `IJsSet`;
- `ArrayBuffer` is wrapped as `IJsArrayBuffer`;
- Objects are wrapped as `IJsObject`;
- DOM nodes get wrapped as both `IJsObject` and `IEventTarget`.

In the code sample above we know that the `document.title` is a string, so we use the generic method overload with the `string` type parameter.

### .NET to JavaScript

The following rules are used to convert .NET into JavaScript types:

- `System.Double` to `Number`;
- `System.String` to `string`;
- `System.Boolean` to `boolean`;
- `null` to `null`;
- `System.Numerics.BigInteger` to `BigInt`;
- `IJsSymbol` to an appropriate JavaScript `Symbol`;
- `IJsPromise` to an appropriate JavaScript `Promise`;
- `IJsArray` to an appropriate JavaScript `Array`;
- `IJsMap` to an appropriate JavaScript `Map`;
- `IJsSet` to an appropriate JavaScript `Set`;
- `IJsArrayBuffer` to an appropriate JavaScript `ArrayBuffer`;
- `IJsObject` to an appropriate JavaScript object;
- `IEventTarget` to an appropriate DOM node object;
- `System.Object` will be wrapped into a JavaScript object.

For collections, see [Working with collections](#working-with-collections).

## DOM wrappers

According to the rules of the automatic type conversion, JavaScript DOM objects get wrapped as both `IJsObject` and `IEventTarget`. You can work with the JavaScript DOM objects using DotNetBrowser DOM API.

In the code sample below, we return the `document` that represents a JavaScript DOM object. In this case, the return value type can be set to `IJsObject` or `IDocument`:


**C#**
```csharp
IDocument document = frame.ExecuteJavaScript<IDocument>("document").Result;
```

**VB**
```vb
Dim document As IDocument = frame.ExecuteJavaScript(Of IDocument)("document").Result
```




**C#**
```csharp
IJsObject document = frame.ExecuteJavaScript<IJsObject>("document").Result;
```

**VB**
```vb
Dim document As IJsObject = frame.ExecuteJavaScript(Of IJsObject)("document").Result
```



## Working with JsObject

To work with JavaScript objects from .NET code, use the `IJsObject` interface. This interface allows working with the object properties and calling its functions.

The complete example is available in our repository:
[C#](https://github.com/TeamDev-IP/DotNetBrowser-Examples/tree/v4/csharp/console/JavaScriptObjects),
[VB](https://github.com/TeamDev-IP/DotNetBrowser-Examples/tree/v4/vbnet/console/JavaScriptObjects).

### Properties

To get property names of a JavaScript object, including properties from the prototype objects, use the `IJsObjectPropertyCollection.Names` property:


**C#**
```csharp
IEnumerable<string> propertyNames = jsObject.Properties.Names;
```

**VB**
```vb
Dim propertyNames As IEnumerable(Of String) = jsObject.Properties.Names
```



To check whether JavaScript object has a specified property, use the `IJsObjectPropertyCollection.Contains(string)` method:


**C#**
```csharp
bool has = jsObject.Properties.Contains("<property-name>");
```

**VB**
```vb
Dim has As Boolean = jsObject.Properties.Contains("<property-name>")
```



To get a value of the JavaScript object property by its name, use `Properties[string]`. See the code sample below:


**C#**
```csharp
IJsObject document = frame.ExecuteJavaScript<IJsObject>("document").Result;
object title = document.Properties["title"];
```

**VB**
```vb
Dim document As IJsObject = frame.ExecuteJavaScript(Of IJsObject)("document").Result
Dim title As Object = document.Properties("title")
```



The `Properties[string]` can also be used to set the properties of the JavaScript object. For example:


**C#**
```csharp
document.Properties["title"] = "New Title";
```

**VB**
```vb
document.Properties("title") = "New Title"
```



The return value is `System.Object` that can be set to the required type. For details, refer to the [Type Conversion](#type-conversion) section.

You can remove a property using the following approach:


**C#**
```csharp
bool success = jsObject.Properties.Remove("<property-name>");
```

**VB**
```vb
Dim success As Boolean = jsObject.Properties.Remove("<property-name>")
```



### Functions

To call a function with the required name and arguments, use the `Invoke(string methodName, object... args)` method. The code sample below demonstrates how to call the `document.getElementById()` JavaScript function:


**C#**
```csharp
IJsObject element = document.Invoke("getElementById", "demo");
```

**VB**
```vb
Dim element As IJsObject = document.Invoke("getElementById", "demo")
```



...which is equivalent to the following code in JavaScript:

```js
var element = document.getElementById("demo");
```

**Note**
The method throws `JsException` if an error occurs during the function execution.


### Dynamic type

You can perform calls to JavaScript objects as shown below:


**C#**
```csharp
dynamic document = Browser.MainFrame.ExecuteJavaScript("document").Result;
document.write("Hello world!");
```

**VB**
```vb
Dim document As Object = Browser.MainFrame.ExecuteJavaScript("document").Result
document.write("Hello world!")
```



Here is a more complex example demonstrating how to work with `XMLHttpRequest` and send AJAX request using the 
<span class="code-tab-content inline" lang="C#">dynamic type:</span>
<span class="code-tab-content inline" lang="VB">late binding:</span>


**C#**
```csharp
dynamic xhr = browser.MainFrame.ExecuteJavaScript("new XMLHttpRequest()").Result;
var url = "https://jsonplaceholder.typicode.com/todos/1";
xhr.open("GET", url, true);

// Execute function on readystatechange.
xhr.onreadystatechange = (Action<dynamic>)((o) =>
{
    if (xhr.readyState == 4 && xhr.status == 200)
    {
        System.Console.WriteLine(xhr.responseText);
    }
});
// Send our request.
xhr.send();

// Wait in the main thread to see the response printed out.
Thread.Sleep(10000);
```

**VB**
```vb
Dim xhr As Object
xhr = browser.MainFrame.ExecuteJavaScript("new XMLHttpRequest()").Result
Dim url = "https://jsonplaceholder.typicode.com/todos/1"
xhr.open("GET", url, true)

' Execute function on readystatechange.
xhr.onreadystatechange = Sub (o As Object)
    If xhr.readyState = 4 And xhr.status = 200
        System.Console.WriteLine(xhr.responseText.ToString())
    End If
End Sub
' Send the request.
xhr.send()

' Wait in the main thread to see the response printed out.
Thread.Sleep(10000)
```



## Working with JavaScript functions

Since DotNetBrowser [2.1](https://teamdev.com/dotnetbrowser/releases/2020/v2-1/), you can work with the JavaScript functions directly from the .NET code and pass the reference to a function from JavaScript to .NET. For example: 


**C#**
```csharp
IJsFunction alert = frame.ExecuteJavaScript<IJsFunction>("window.alert").Result;
alert?.Invoke(window, "Hello world!");
```

**VB**
```vb
Dim alert As IJsFunction = frame.ExecuteJavaScript(Of IJsFunction)("window.alert").Result
alert?.Invoke(window, "Hello world!")
```



## Working with JavaScript Promises

Since DotNetBrowser [2.7](https://teamdev.com/dotnetbrowser/releases/2021/v2-7/) you can work with the JavaScript Promises directly without a need to create a wrapper over `IJsObject`. For example:


**C#**
```csharp
IJsPromise promise = browser.MainFrame
                            .ExecuteJavaScript<IJsPromise>("Promise.resolve(\"test\")")
                            .Result;

// Invoke some .NET code when the promise is fulfilled or rejected.
promise.Then(o => Console.WriteLine("Promise fulfilled"),
             e => Console.WriteLine("Promise rejected"));
```

**VB**
```vb
Dim promise As IJsPromise =
    browser1.MainFrame.ExecuteJavaScript(
        Of IJsPromise)("Promise.resolve(""test"")").Result

' Invoke some .NET code when the promise is fulfilled or rejected.
promise.Then(Sub(o) Console.WriteLine("Promise fulfilled"), 
             Sub(e) Console.WriteLine("Promise rejected"))
```



The complete example is available in our repository:
[C#](https://github.com/TeamDev-IP/DotNetBrowser-Examples/tree/v4/csharp/console/JavaScriptBridge.Promises),
[VB](https://github.com/TeamDev-IP/DotNetBrowser-Examples/tree/v4/vbnet/console/JavaScriptBridge.Promises).

To return a promise from a .NET method to JavaScript, see
[Asynchronous methods](#asynchronous-methods).

## Working with collections

JavaScript arrays, maps, sets, and array buffers come to .NET as `IJsArray`,
`IJsMap`, `IJsSet`, and `IJsArrayBuffer`. These objects work with the
JavaScript collection itself. To copy its contents into a .NET collection, call
`ToReadOnlyList<T>()`, `ToReadOnlyDictionary<TKey, TVal>()`,
`ToReadOnlyCollection<T>()`, or `ToByteArray()`:


**C#**
```csharp
IJsArray array = frame.ExecuteJavaScript<IJsArray>("['Cabbage', 'Turnip']").Result;
IReadOnlyList<string> vegetables = array.ToReadOnlyList<string>();

IJsMap map = frame.ExecuteJavaScript<IJsMap>("new Map([[1, 'one'], [2, 'two']])").Result;
IReadOnlyDictionary<double, string> numbers = map.ToReadOnlyDictionary<double, string>();
```

**VB**
```vb
Dim array As IJsArray = frame.ExecuteJavaScript(Of IJsArray)("['Cabbage', 'Turnip']").Result
Dim vegetables As IReadOnlyList(Of String) = array.ToReadOnlyList(Of String)()

Dim map As IJsMap = frame.ExecuteJavaScript(Of IJsMap)("new Map([[1, 'one'], [2, 'two']])").Result
Dim numbers As IReadOnlyDictionary(Of Double, String) = map.ToReadOnlyDictionary(Of Double, String)()
```



The `IJs*` collection interfaces are in the `DotNetBrowser.Js.Collections`
namespace. JavaScript numbers become `double` in collections too. A map with
number keys reads back with `double` keys, and `ToReadOnlyList<int>()` on an
array of numbers throws `InvalidCastException`.

To pass a .NET collection to JavaScript as a JavaScript collection, create a
copy in the frame with `IFrame.CreateJsArray()`, `CreateJsMap()`,
`CreateJsSet()`, or `CreateJsArrayBuffer()`:


**C#**
```csharp
IJsArray ids = frame.CreateJsArray(new[] { 1, 2, 3 });
IDictionary<string, int> scores = new Dictionary<string, int> { { "Ann", 3 } };
IJsMap scoreMap = frame.CreateJsMap(scores);

IJsObject window = frame.ExecuteJavaScript<IJsObject>("window").Result;
window.Properties["ids"] = ids;
window.Properties["scores"] = scoreMap;
```

**VB**
```vb
Dim ids As IJsArray = frame.CreateJsArray({1, 2, 3})
Dim scores As IDictionary(Of String, Integer) =
    New Dictionary(Of String, Integer) From {{"Ann", 3}}
Dim scoreMap As IJsMap = frame.CreateJsMap(scores)

Dim window As IJsObject = frame.ExecuteJavaScript(Of IJsObject)("window").Result
window.Properties("ids") = ids
window.Properties("scores") = scoreMap
```



`CreateJsMap()` has overloads for `IDictionary<TKey, TValue>` and
`IReadOnlyDictionary<TKey, TValue>`. `Dictionary<TKey, TValue>` implements
both, so a call with a `Dictionary<TKey, TValue>` variable is ambiguous and
doesn't compile. Declare the variable with one of these interfaces, as above.

If you pass a .NET collection itself, JavaScript gets a wrapper of the .NET
object, not a JavaScript collection: `Array.isArray()` returns `false`, and
`length` and `for...of` don't work. To make a JavaScript copy on the JavaScript
side, call the method that DotNetBrowser adds to the wrapper:

- `ToJsArray()` and `ToJsSet()` for `List<T>`, `HashSet<T>`, and other generic
  collections with one type argument;
- `ToJsMap()` for `IDictionary<TKey, TValue>` and
  `IReadOnlyDictionary<TKey, TValue>`;
- `ToJsArrayBuffer()` for `byte[]`.

For example, if you [injected](#calling-net-from-javascript) a .NET
`List<string>` as `window.names`:

```js
const names = window.names.ToJsArray();
console.log(Array.isArray(names)); // true
```

**Important**
Currently, some .NET collections don't work in JavaScript. An array other than
`byte[]`, such as `int[]`, has no `ToJsArray()`, and JavaScript can't read its
elements by index. Calling a .NET method that returns `Dictionary.Keys` or the
result of some LINQ methods, such as `Select()`, throws an error. A collection
of a type that isn't generic, such as your class that derives from
`List<string>`, or the result of an iterator method, has no `ToJsArray()`.
Return such a collection as a `List<T>`, for example by calling `ToList()`, or
pass it with `CreateJsArray()`. In a [Native AOT](https://teamdev.com/dotnetbrowser/docs/guides/gs/aot-support/)
application, `ToJsArray()`, `ToJsSet()`, and `ToJsMap()` throw for collections
of value types, such as `List<int>`. Pass a list with `CreateJsArray()` there.


The complete example is available in our repository:
[C#](https://github.com/TeamDev-IP/DotNetBrowser-Examples/tree/v4/csharp/console/JavaScriptBridge.Arrays),
[VB](https://github.com/TeamDev-IP/DotNetBrowser-Examples/tree/v4/vbnet/console/JavaScriptBridge.Arrays).

## Calling .NET from JavaScript

When you pass a `System.Object` as a property value or an argument while calling JavaScript 
function, the .NET object will be automatically converted/wrapped into a JavaScript object. It allows injecting .NET objects into JavaScript and invoking its public methods from the JavaScript code.

The code samples below demonstrates how to pass a .NET object as a property value and call its public method from JavaScript:


**C#**
```csharp
public class MyObject {

    public string SayHelloTo(string firstName) {
        return "Hello " + firstName + "!";
    }
}
```

**VB**
```vb
Public Class MyObject
    Public Function SayHelloTo(ByVal firstName As String) As String
        Return "Hello " & firstName & "!"
    End Function
End Class
```




**C#**
```csharp
IJsObject window = frame.ExecuteJavaScript<IJsObject>("window").Result;
window.Properties["MyObject"] = new MyObject();
```

**VB**
```vb
Dim window As IJsObject = frame.ExecuteJavaScript(Of IJsObject)("window").Result
window.Properties("MyObject") = New MyObject()
```



After that, you can refer to the object and call its method from the JavaScript code:

```js
console.log(window.MyObject.SayHelloTo("John"));
```

The Console output is as follows:

```
Hello John!
```

In a [Native AOT](https://teamdev.com/dotnetbrowser/docs/guides/gs/aot-support/) application, JavaScript can call
the members of an injected object only if its class is preserved with the
`DynamicDependency` attribute. Otherwise, JavaScript gets the `No such member`
error.

The complete example is available in our repository:
[C#](https://github.com/TeamDev-IP/DotNetBrowser-Examples/tree/v4/csharp/console/JavaScriptBridge),
[VB](https://github.com/TeamDev-IP/DotNetBrowser-Examples/tree/v4/vbnet/console/JavaScriptBridge).

### Type conversion

The JavaScript-.NET bridge provides automatic types conversion functionality when 
calling a public method of the injected .NET object from JavaScript.

The library automatically convert the given JavaScript `Number` to the required .NET type **if 
it is possible**. If we detect that the given number cannot be converted to, for example, a .NET 
`byte` without data loss, then the library throws an exception and notifies JavaScript that there is 
no appropriate .NET method. If the given value can be converted without data loss, then the library 
converts it and invokes the appropriate .NET method.

For example, if you inject the following .NET object into JavaScript:


**C#**
```csharp
public sealed class MyObject {

    public int Method(int intValue) {
        return intValue;
    }
}
```

**VB**
```vb
Public NotInheritable Class MyObject
    Public Function Method(ByVal intValue As Integer) As Integer
        Return intValue
    End Function
End Class
```




After that, you can call it from JavaScript and pass the JavaScript `Number` value that can be converted to 
an `Integer` without data loss:

```javascript
window.MyObject.Method(123);
```

However, if you pass `Double` value that cannot be converted to an `Integer` without data loss, you get the following error:

```javascript
window.MyObject.Method(3.14); // <- error
```

### Injecting delegates

The other way to call .NET from JavaScript is injecting delegates.

JavaScript-.NET bridge allows you to associate a delegate with a JavaScript property. Such a delegate will be treated as a function that can be invoked in JavaScript code.

For example, you can register a JavaScript function associated with the delegate 
using the following code:


**C#**
```csharp
IJsObject window = frame.ExecuteJavaScript<IJsObject>("window").Result;
if (window != null) {
    window.Properties["sayHello"] = (Func<string, string>) ((name) => "Hello, " + name);
}
```

**VB**
```vb
Dim window As IJsObject = frame.ExecuteJavaScript(Of IJsObject)("window").Result
If window IsNot Nothing Then
    window.Properties("sayHello") = CType(Function(name) "Hello, " & name, 
        Func(Of String, String))
End If
```



Now, you can invoke this function in JavaScript the following way:

```javascript
window.sayHello('John');
```
**Important**
The type conversion rules do not apply to the delegates. The JavaScript `Number` is always interpreted as `Double` in this case.
Declare number parameters of delegates as `double`.


In a [Native AOT](https://teamdev.com/dotnetbrowser/docs/guides/gs/aot-support/) application, an injected
delegate works only if its type, such as `Func<string, string>`, is preserved
with the `DynamicDependency` attribute. Otherwise, JavaScript gets the
`No such method` error.

### Return values

A string, a number, a boolean, or `null` that a .NET method returns reaches
JavaScript as a JavaScript value. An object of a class reaches JavaScript as a
wrapper of the .NET object. JavaScript can read and set its public properties
and fields and call its public methods by their .NET names, and the changes go
to the .NET object. Reading a member that the .NET object doesn't have throws an
error, and so does adding a new property.

Values of .NET numeric types, such as `int` and `decimal`, and of enums reach
JavaScript as numbers. `DateTime`, `TimeSpan`, and structs that you define
aren't supported: calling a method that returns one throws the
`Unsupported type` error. JavaScript also can't call a method that takes a
struct that you define.

**Important**
Currently, nullable value types, such as `int?`, work only as return values.
Calling a method that takes such a parameter throws the `No such method` error,
and setting a property or a field of such a type throws the
`Type conversion not supported` error. Declare the parameter, property, or field
with a non-nullable type.


**Important**
Currently, if a .NET method throws an exception, JavaScript catches the string
"Exception has been thrown by the target of an invocation.", not an `Error`. The
string doesn't contain the message of your exception. To report an error to
JavaScript, catch the exception in the .NET method and return a result that says
what went wrong.


### Asynchronous methods

A .NET method can return `Task` or `Task<TResult>`. JavaScript gets the task as
a .NET object, not as a promise, so `await` doesn't work on it. Call
`ToJsPromise()` on the task to get a JavaScript `Promise`:


**C#**
```csharp
public class MyObject
{
    public async Task<string> LoadData(string id)
    {
        // Simulates a slow operation, such as a web request.
        await Task.Delay(1000);
        return "Data for " + id;
    }
}
```

**VB**
```vb
Public Class MyObject
    Public Async Function LoadData(id As String) As Task(Of String)
        ' Simulates a slow operation, such as a web request.
        Await Task.Delay(1000)
        Return "Data for " & id
    End Function
End Class
```



Call it in an `async` function or a module:

```js
const data = await window.MyObject.LoadData('42').ToJsPromise();
```

The page keeps running while the task runs. When the task completes, the promise
is fulfilled or rejected:

- A `Task<TResult>` that completes successfully fulfills the promise with its
  result. For a `Task` without a result, see the note below.
- A failed task rejects the promise with the `AggregateException` of the task.
  JavaScript gets a wrapper of the .NET object, not an `Error`, so read
  `e.Message`, not `e.message`. The original exception is in the
  `InnerException` property.
- A canceled task rejects the promise with `null`.

```js
try {
    await window.MyObject.LoadData('42').ToJsPromise();
} catch (e) {
    // In Native AOT, read e.Message instead. See the note below.
    console.log(e === null ? 'Canceled' : e.InnerException.Message);
}
```

`ToJsPromise()` works the same way on a task that an
[injected delegate](#injecting-delegates) returns.

**Important**
Currently, the promise of a `Task` without a result may never be fulfilled, so
`await` never returns. This happens, for example, for the task of an `async`
method that returns `Task`, such as `async Task SaveAsync()`. The same happens
for a task whose result is `DateTime`, `TimeSpan`, or a struct that you define.
Return `Task<string>` instead.

Currently, if the result of the task is a .NET object, such as an object of your
class or an array, the promise is rejected with the `No such member: then`
error. Return a JSON string instead.

Currently, in a [Native AOT](https://teamdev.com/dotnetbrowser/docs/guides/gs/aot-support/) application,
`ToJsPromise()` throws for a task whose result is a value type, such as
`Task<int>` or `Task<bool>`, and for the task of an `async` method that returns
`Task`. Return `Task<string>` there too. The rejection object there has no
`InnerException`, and its `Message` includes the message of the original
exception.


### Threads

DotNetBrowser calls injected methods and delegates on thread-pool threads, not
on the UI thread. While a synchronous method runs, the JavaScript that called it
waits, and so do the other scripts of the page. For long work, return a task, as
described in [Asynchronous methods](#asynchronous-methods).

To update the UI from such a method, post the update to the UI thread with a
non-blocking call, such as `Control.BeginInvoke()` in Windows Forms or
`Dispatcher.BeginInvoke()` in WPF. Inject a small class that holds the control
to update, not the form itself. The page can call every public member of an
injected object, such as `Close()` of a form, and `GetType()` gives it access to
.NET reflection, so inject objects only into pages whose content you control.
Here, the class holds only the label:


**C#**
```csharp
// A class that JavaScript calls. It holds the label, not the form.
public class StatusBridge
{
    private readonly Label statusLabel;

    public StatusBridge(Label statusLabel)
    {
        this.statusLabel = statusLabel;
    }

    public void UpdateStatus(string text)
    {
        statusLabel.BeginInvoke((Action)(() => statusLabel.Text = text));
    }
}
```

**VB**
```vb
' A class that JavaScript calls. It holds the label, not the form.
Public Class StatusBridge
    Private ReadOnly statusLabel As Label

    Public Sub New(statusLabel As Label)
        Me.statusLabel = statusLabel
    End Sub

    Public Sub UpdateStatus(text As String)
        statusLabel.BeginInvoke(New Action(Sub() statusLabel.Text = text))
    End Sub
End Class
```



Don't use a blocking call such as `Control.Invoke()` or `Dispatcher.Invoke()`.
If the UI thread waits for `ExecuteJavaScript()` at that moment, for example
through `Task.Result`, the two threads wait for each other, and the UI freezes.
Waiting for JavaScript in an injected method, for example through
`ExecuteJavaScript().Result`, is safe. For the rules that apply to all
DotNetBrowser callbacks, see [Updating the UI from handlers and
events](docs/guides/design/#updating-the-ui-from-handlers-and-events).

The complete example is available in our repository:
[C#](https://github.com/TeamDev-IP/DotNetBrowser-Examples/tree/v4/csharp/winforms/JavaScriptBridge),
[VB](https://github.com/TeamDev-IP/DotNetBrowser-Examples/tree/v4/vbnet/winforms/JavaScriptBridge).

### Member names

By default, JavaScript uses the names of .NET members as they are, for example
`window.MyObject.SayHelloTo()`. To use other names, set
`IBrowser.ConvertJsNameHandler`. DotNetBrowser calls the handler for each member
when it passes a .NET object to JavaScript, so set the handler before you inject
the object.

Convert only the members of your own types:


**C#**
```csharp
browser.ConvertJsNameHandler =
    new Handler<ConvertJsNameParameters, ConvertJsNameResponse>(p =>
        p.MemberInfo.DeclaringType == typeof(MyObject)
            ? ConvertJsNameResponse.CamelCase
            : ConvertJsNameResponse.NoConversion);
```

**VB**
```vb
browser.ConvertJsNameHandler =
    New Handler(Of ConvertJsNameParameters, ConvertJsNameResponse)(
        Function(p) If(p.MemberInfo.DeclaringType Is GetType(MyObject),
                       ConvertJsNameResponse.CamelCase,
                       ConvertJsNameResponse.NoConversion))
```



With this handler, JavaScript calls `window.MyObject.sayHelloTo('John')`. To
give a member a name of your choice, return `ConvertJsNameResponse.ConvertTo()`.

**Important**
Currently, the handler is also called for the members of delegates that you
pass to JavaScript, including the callbacks of `IJsPromise.Then()`.
Renaming those members breaks the delegates: JavaScript can't call them, and
the callbacks are never called.


The complete example is available in our repository:
[C#](https://github.com/TeamDev-IP/DotNetBrowser-Examples/tree/v4/csharp/console/JavaScriptBridge.NameConverter),
[VB](https://github.com/TeamDev-IP/DotNetBrowser-Examples/tree/v4/vbnet/console/JavaScriptBridge.NameConverter).

### Pages written for the WebBrowser control

Pages written for the WebBrowser control call .NET through `window.external`,
which is the object in the `WebBrowser.ObjectForScripting` property. To keep
such pages working, assign your object to `window.external` in
`InjectJsHandler`. Your object replaces the `window.external` object of
Chromium in that frame. The class doesn't need the `ComVisible` attribute:


**C#**
```csharp
// ObjectForScripting is your class with the methods that the page calls.
browser.InjectJsHandler = new Handler<InjectJsParameters>(args =>
{
    // Inject the object only into the main frame of your own site.
    // The trailing slash makes this match the exact scheme, host, and port.
    if (!args.Frame.IsMain
        || !args.Frame.Browser.Url.StartsWith("https://www.example.com/",
                                              StringComparison.Ordinal))
    {
        return;
    }

    IJsObject window = args.Frame.ExecuteJavaScript<IJsObject>("window").Result;
    window.Properties["external"] = new ObjectForScripting();
});
```

**VB**
```vb
' ObjectForScripting is your class with the methods that the page calls.
browser.InjectJsHandler = New Handler(Of InjectJsParameters)(Sub(args)
    ' Inject the object only into the main frame of your own site.
    ' The trailing slash makes this match the exact scheme, host, and port.
    If Not args.Frame.IsMain OrElse
       Not args.Frame.Browser.Url.StartsWith("https://www.example.com/",
                                             StringComparison.Ordinal) Then
        Return
    End If

    Dim window As IJsObject = args.Frame.ExecuteJavaScript(Of IJsObject)("window").Result
    window.Properties("external") = New ObjectForScripting()
End Sub)
```



The handler is called for every frame and after each navigation, so the sample
checks both the frame and the address of the page. Without the check, iframes,
including iframes from other origins, get `window.external` too, and so does any
site that the main frame navigates to. With the check, an iframe from the same
origin can still use the object as `window.parent.external`, and an iframe from
another origin can't. Every frame that gets the object can call all its public
members, including `GetType()`, which gives access to .NET reflection and,
through it, to the rest of the application. Inject objects only into pages
whose content you control.

The complete example is available in our repository:
[C#](https://github.com/TeamDev-IP/DotNetBrowser-Examples/tree/v4/csharp/console/InjectObjectForScripting),
[VB](https://github.com/TeamDev-IP/DotNetBrowser-Examples/tree/v4/vbnet/console/InjectObjectForScripting).

## Console messages

DotNetBrowser allows receiving all output messages sent to the Console using the `console.log()` JavaScript function. You can _listen_ to the messages with the following levels:
- `DEBUG`
- `LOG`
- `WARNING`
- `ERROR`

To get a notification on the Console receives a message, use the `ConsoleMessageReceived` event. See the code sample below:


**C#**
```csharp
browser.ConsoleMessageReceived += (s, e) => {
    string consoleMessage = e.Message;
    ConsoleMessageReceivedEventArgs.MessageLevel level = e.Level;
};
```

**VB**
```vb
AddHandler browser.ConsoleMessageReceived, Sub(s, e)
    Dim consoleMessage As String = e.Message
    Dim level As ConsoleMessageReceivedEventArgs.MessageLevel = e.Level
End Sub
```



## Working with JSON

DotNetBrowser JS - .NET Bridge API allows converting a string that represents JSON to a JavaScript object/objects. The code sample below demonstrates how to create a JavaScript object from the JSON string:


**C#**
```csharp
string jsonString = "[123, \"Hello\"]";
IJsObject jsObject = browser.MainFrame.ParseJsonString<IJsObject>(jsonString);
```

**VB**
```vb
Dim jsonString As String = "[123, ""Hello""]"
Dim jsObject As IJsObject = browser.MainFrame.ParseJsonString(Of IJsObject)(jsonString)
```



**Note**
If you try parsing the string value that doesn't represent a valid JSON, a `JsException` is thrown. 


In the code sample above, the `"[123, \"Hello\"]"` JSON string is converted into an appropriate JavaScript object. In this case, it will be converted to an array. 
To work with it as an array, request `IJsArray`:
`ParseJsonString<IJsArray>(jsonString)`.

It is possible to convert `IJsObject` into a JSON string using the `ToJsonString()` extension method. It returns a string equivalent to JavaScript `JSON.stringify()` method:


**C#**
```csharp
string jsonRepresentation = jsObject.ToJsonString();
```

**VB**
```vb
Dim jsonRepresentation As String = jsObject.ToJsonString()
```



## Passing large data

DotNetBrowser enforces the string length limit of the JavaScript engine of
Chromium: 536,870,888 characters in a 64-bit process and 268,435,440 in a 32-bit
process. Passing a longer .NET string to JavaScript throws `ArgumentException`.

Each call to `IJsArray`, `IJsObject`, and other wrappers of JavaScript objects
is a separate call to JavaScript. To pass many values at once, use a JSON
string. It's much faster than reading the values one by one through
`IJsArray` and `IJsObject`:


**C#**
```csharp
string json = frame.ExecuteJavaScript<string>("JSON.stringify(window.orders)").Result;
JsonSerializerOptions options = new JsonSerializerOptions(JsonSerializerDefaults.Web);
List<Order> orders = JsonSerializer.Deserialize<List<Order>>(json, options);
```

**VB**
```vb
Dim json As String = frame.ExecuteJavaScript(Of String)("JSON.stringify(window.orders)").Result
Dim options As New JsonSerializerOptions(JsonSerializerDefaults.Web)
Dim orders As List(Of Order) = JsonSerializer.Deserialize(Of List(Of Order))(json, options)
```



In this sample, `Order` is your class for one element of the array, and
`JsonSerializer` is from the `System.Text.Json` namespace. On .NET Framework,
install the `System.Text.Json` package. `JsonSerializerDefaults.Web` matches the
camel-case names of JavaScript, such as `id`, to .NET properties, such as `Id`.
To pass a JSON string from .NET to JavaScript, use `ParseJsonString()`, as
described in [Working with JSON](#working-with-json). Use `IJsObject` when you
need a live reference to a JavaScript object, for example to call its methods or
to change it.

# <a id="DotNetBrowser_Chromium"></a> Namespace DotNetBrowser.Chromium

### Classes

 [ChromiumBinariesExtractor](DotNetBrowser.Chromium.md#DotNetBrowser_Chromium_ChromiumBinariesExtractor)

A tool that is used to extract the corresponding Chromium binaries.

 [ChromiumInfo](DotNetBrowser.Chromium.md#DotNetBrowser_Chromium_ChromiumInfo)

Provides information about the Chromium engine used in DotNetBrowser.

## <a id="DotNetBrowser_Chromium_ChromiumBinariesExtractor"></a> Class ChromiumBinariesExtractor

Namespace: [DotNetBrowser.Chromium](DotNetBrowser.Chromium.md)  
Assembly: DotNetBrowser.Core.dll  

A tool that is used to extract the corresponding Chromium binaries.

```csharp
public sealed class ChromiumBinariesExtractor
```

##### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ChromiumBinariesExtractor](DotNetBrowser.Chromium.md#DotNetBrowser_Chromium_ChromiumBinariesExtractor)

##### Inherited Members

[object.Equals\(object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.ReferenceEquals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

### Constructors

#### <a id="DotNetBrowser_Chromium_ChromiumBinariesExtractor__ctor_DotNetBrowser_Engine_BinariesExtractionOptions_"></a> ChromiumBinariesExtractor\(BinariesExtractionOptions\)

Creates and initializes an instance of <xref href="DotNetBrowser.Chromium.ChromiumBinariesExtractor" data-throw-if-not-resolved="false"></xref>.

```csharp
public ChromiumBinariesExtractor(BinariesExtractionOptions extractionOptions = null)
```

##### Parameters

`extractionOptions` [BinariesExtractionOptions](DotNetBrowser.Engine.md#DotNetBrowser_Engine_BinariesExtractionOptions)

the extraction options that are used to configure the binaries extractor.

### Properties

#### <a id="DotNetBrowser_Chromium_ChromiumBinariesExtractor_DefaultChromiumDirectory"></a> DefaultChromiumDirectory

The default directory that will be used for binaries extraction
if a different location is not specified in the <xref href="DotNetBrowser.Engine.EngineOptions.ChromiumDirectory" data-throw-if-not-resolved="false"></xref>.

```csharp
public string DefaultChromiumDirectory { get; }
```

##### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

##### Remarks

On Windows and macOS, this directory is in the temporary directory of the current user.
On Linux, it is in the data directory of the current user, usually
<code>~/.local/share/.DotNetBrowser/chromium</code>, because the Linux temporary directory is
shared by all users.

##### Exceptions

 [ChromiumBinariesMissingException](DotNetBrowser.Engine.md#DotNetBrowser_Engine_ChromiumBinariesMissingException)

On Linux, the current user has no home directory, or its path is relative. Set <xref href="DotNetBrowser.Engine.EngineOptions.ChromiumDirectory" data-throw-if-not-resolved="false"></xref>
in this case.

### Methods

#### <a id="DotNetBrowser_Chromium_ChromiumBinariesExtractor_ExtractBinariesIfNecessary_DotNetBrowser_Engine_EngineOptions_"></a> ExtractBinariesIfNecessary\(EngineOptions\)

Locate and extract the Chromium binaries if the corresponding binaries were not extracted yet
or cannot be found at the location specified in <xref href="DotNetBrowser.Engine.EngineOptions.ChromiumDirectory" data-throw-if-not-resolved="false"></xref>.

<p>
    If the <xref href="DotNetBrowser.Engine.EngineOptions.ChromiumDirectory" data-throw-if-not-resolved="false"></xref> is not specified, the
    <xref href="DotNetBrowser.Chromium.ChromiumBinariesExtractor.DefaultChromiumDirectory" data-throw-if-not-resolved="false"></xref> value will be used for binaries extraction.
</p>

```csharp
public void ExtractBinariesIfNecessary(EngineOptions options)
```

##### Parameters

`options` [EngineOptions](DotNetBrowser.Engine.md#DotNetBrowser_Engine_EngineOptions)

the <xref href="DotNetBrowser.Engine.EngineOptions" data-throw-if-not-resolved="false"></xref> instance to use.

## <a id="DotNetBrowser_Chromium_ChromiumInfo"></a> Class ChromiumInfo

Namespace: [DotNetBrowser.Chromium](DotNetBrowser.Chromium.md)  
Assembly: DotNetBrowser.Core.dll  

Provides information about the Chromium engine used in DotNetBrowser.

```csharp
public static class ChromiumInfo
```

##### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ChromiumInfo](DotNetBrowser.Chromium.md#DotNetBrowser_Chromium_ChromiumInfo)

##### Inherited Members

[object.Equals\(object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

### Fields

#### <a id="DotNetBrowser_Chromium_ChromiumInfo_Version"></a> Version

The current version of the underlying Chromium engine.

```csharp
public static readonly Version Version
```

##### Field Value

 [Version](https://learn.microsoft.com/dotnet/api/system.version)

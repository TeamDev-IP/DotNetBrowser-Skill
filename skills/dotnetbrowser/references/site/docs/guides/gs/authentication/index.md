
# Authentication

**Lead**
This guide provides the list of supported authentication types, describes how to handle various authentication requests, and explains single sign-on.


## Proxy, Basic, Digest, and NTLM authentication

To handle Proxy, Basic, Digest or NTLM authentication, use the `AuthenticateHandler`. You can provide the required username and password programmatically, display a username/password prompt, or just cancel an authentication request.

To check whether the authentication request is issued by a proxy server, use the `AuthenticateParameters.IsProxy` property. See the code sample below:


**C#**
```csharp
network.AuthenticateHandler = new Handler<AuthenticateParameters, AuthenticateResponse>(p =>
{
    if (p.IsProxy)
    {
        // This authentication request is issued by a proxy server.
    }
    // ...
});
```

**VB**
```vb
network.AuthenticateHandler = 
    New Handler(Of AuthenticateParameters, AuthenticateResponse)(Function(p)
        If p.IsProxy Then
            ' This authentication request is issued by a proxy server.
        End If
        ' ...
    End Function)
```



The following code sample demonstrates how to provide the required credentials:


**C#**
```csharp
network.AuthenticateHandler = new Handler<AuthenticateParameters, AuthenticateResponse>(p =>
    AuthenticateResponse.Continue("<username>", "<password>"));
```

**VB**
```vb
network.AuthenticateHandler = 
    New Handler(Of AuthenticateParameters, AuthenticateResponse)(Function(p) 
        Return AuthenticateResponse.Continue("<username>", "<password>")
    End Function)
```



To cancel the authentication request, use the following approach:


**C#**
```csharp
network.AuthenticateHandler = new Handler<AuthenticateParameters, AuthenticateResponse>(p =>
    AuthenticateResponse.Cancel());
```

**VB**
```vb
network.AuthenticateHandler = 
    New Handler(Of AuthenticateParameters, AuthenticateResponse)(Function(p) 
        Return AuthenticateResponse.Cancel()
    End Function)
```



## HTTPS client certificate

At the start of an SSL or TLS session, the web server may require the client application to submit a client certificate for authentication. Upon receiving the certificate, the server uses it to identify the certificate's source and determine whether the client should be given an access.

If the web server is enabled with the client certificate authentication, only the users who attempt to connect from the clients with the valid client certificates succeed. 

By default, DotNetBrowser cancels all certificates. To perform authentication and select the desired client certificate, use the `SelectCertificateHandler`. You can instruct the web server which one to use:


**C#**
```csharp
// Select the last client certificate in the list of available
// client certificates.
browser.SelectCertificateHandler = 
    new Handler<SelectCertificateParameters, SelectCertificateResponse>(p =>
    {
        return SelectCertificateResponse.Select(p.Certificates.Count() - 1);
    });
```

**VB**
```vb
' Select the last client certificate in the list of available
' client certificates.
browser.SelectCertificateHandler = 
    New Handler(Of SelectCertificateParameters, SelectCertificateResponse)(Function(p)
        Return SelectCertificateResponse.Select(p.Certificates.Count() - 1)
    End Function)
```



It is also possible to display a dialog to select the required available client certificates.

To cancel a client certificate authentication, use the following approach:


**C#**
```csharp
browser.SelectCertificateHandler = 
    new Handler<SelectCertificateParameters, SelectCertificateResponse>(p =>
    {
        return SelectCertificateResponse.Cancel();
    });
```

**VB**
```vb
browser.SelectCertificateHandler = 
    New Handler(Of SelectCertificateParameters, SelectCertificateResponse)(Function(p)
        Return SelectCertificateResponse.Cancel()
    End Function)
```



### Custom client certificate

DotNetBrowser allows selecting a custom client certificate that is not installed, and as a result, is not available in the given list of the client certificates. The following example demonstrates how to select a custom client certificate:


**C#**
```csharp
string clientCertFile = "<cert-file>.pfx";
string clientCertPassword = "<cert-password>";
// ...
X509Certificate2 certificate = new X509Certificate2(Path.GetFullPath(clientCertFile),
                                                    clientCertPassword,
                                                    X509KeyStorageFlags.Exportable);
Certificate cert = new Certificate(certificate);

browser.SelectCertificateHandler
    = new Handler<SelectCertificateParameters, SelectCertificateResponse>(p =>
    {
        return SelectCertificateResponse.Select(cert);
    });
```

**VB**
```vb
Dim clientCertFile As String = "<cert-file>.pfx"
Dim clientCertPassword As String = "<cert-password>"
' ...
Dim certificate As New X509Certificate2(Path.GetFullPath(clientCertFile), 
                                        clientCertPassword,
                                        X509KeyStorageFlags.Exportable)
Dim cert As New Certificate(certificate)

browser.SelectCertificateHandler = 
    New Handler(Of SelectCertificateParameters, SelectCertificateResponse)(Function(p)
        Return SelectCertificateResponse.Select(cert)
    End Function)
```



In the code sample above, a custom client certificate is loaded from the `<cert-file>` using PKCS12 keystore and `<cert-password>`, and a `Certificate` with this client certificate is created.

## Single sign-on

With single sign-on (SSO), the user signs in to the organization's identity
provider once and then opens its applications without signing in again. The
sign-in pages of an identity provider are web pages, so most of them need no
special code in DotNetBrowser. Your application decides whether the browser can
use the user's Windows account and where it keeps the sign-in.

### Integrated Windows authentication

With Kerberos or NTLM, the browser signs the user in with their Windows account
and shows no sign-in page. On Windows, Chromium does this only for proxies and
for servers in the Local intranet zone, for example, `http://intranet/` or
another server with a single-label name. For any other server, DotNetBrowser
calls the `AuthenticateHandler` described in
[Proxy, Basic, Digest, and NTLM authentication][guides-basic-auth].

To choose the servers yourself, list them in `ServerWhiteList`. On Windows,
the list replaces the Local intranet check, so also list the intranet servers
that already sign the user in. On macOS and Linux, Chromium uses Kerberos only
for the listed servers. Separate the names with commas. Wildcards are allowed:


**C#**
```csharp
network.HttpAuthPreferences.ServerWhiteList = "*.example.com,intranet";
```

**VB**
```vb
network.HttpAuthPreferences.ServerWhiteList = "*.example.com,intranet"
```



For Kerberos delegation, see `DelegateWhiteList` in the
[Network][guides-network-delegate] guide.

In an incognito profile, Chromium doesn't use the Windows account, even for the
listed servers, and DotNetBrowser calls `AuthenticateHandler` instead. To use
the Windows account in incognito profiles too, add the
`--enable-ambient-authentication-in-private-modes=1` Chromium switch:


**C#**
```csharp
IEngine engine = EngineFactory.Create(new EngineOptions.Builder
{
    ChromiumSwitches = { "--enable-ambient-authentication-in-private-modes=1" }
}.Build());
```

**VB**
```vb
Dim engineOptions As New EngineOptions.Builder()
engineOptions.ChromiumSwitches.Add(
    "--enable-ambient-authentication-in-private-modes=1")

Dim engine As IEngine = EngineFactory.Create(engineOptions.Build())
```



### Microsoft Entra ID

On a Windows device joined to Microsoft Entra ID, Microsoft Edge signs the user
in to Microsoft 365 and other Entra ID applications without a sign-in page. It
also passes the device identity to Conditional Access. Policies that require a
compliant or hybrid-joined device need this identity. Chromium doesn't do this
by default. In DotNetBrowser, the user sees the Microsoft sign-in page, and such
a policy blocks the sign-in.

For Chrome, Microsoft provides the [Microsoft Single Sign On][ms-sso] extension.
It gets the user's sign-in from Windows. See Microsoft's
[documentation][ms-ca-chrome]. Install the extension in the regular profile
that opens the sign-in pages. Don't use an incognito profile, because
Microsoft's device check fails in private modes. To install the extension from
a CRX file, as described in [Installing extensions][guides-ext-install]:


**C#**
```csharp
string crxPath = Path.GetFullPath("microsoft-single-sign-on.crx");
IExtension extension = await profile.Extensions.Install(crxPath);
```

**VB**
```vb
Dim crxPath As String = Path.GetFullPath("microsoft-single-sign-on.crx")
Dim extension As IExtension = Await profile.Extensions.Install(crxPath)
```



To get the CRX file, see
[Downloading CRX from Chrome Web Store][guides-crx]. You don't need to
register anything else: the extension talks to Windows through a native
messaging host that Windows registers for Chrome, and DotNetBrowser looks for
the host where Chrome does.

**Note**
Whether a Conditional Access policy lets the user in depends on the policy and
on the state of the device. Before you deploy, check the sign-in on a device
that is joined to your tenant.


### Other identity providers

Okta, Ping Identity, Keycloak, and other SAML or OpenID Connect providers sign
the user in on their own web pages and need no special API. What is specific
to an embedded browser:

* **Staying signed in.** The provider keeps the sign-in in cookies. By default,
  DotNetBrowser deletes them when the engine closes, so use a regular profile
  and set a permanent [user data directory][guides-user-data-dir]. Even then,
  the user stays signed in after a restart only if the provider sets a
  persistent cookie, for example, when the user selects **Remember me** on the
  sign-in page.
* **One sign-in per profile.** All browsers in a profile share its cookies, so
  they share the sign-in too. To sign in several users at the same time, create
  a [profile][guides-profile] for each of them.
* **Authentication challenges.** If the provider sends an NTLM or Negotiate
  challenge, the browser can answer it with the Windows account under the
  conditions in [Integrated Windows authentication][guides-iwa]. For a Basic
  challenge, or one the browser can't answer, DotNetBrowser calls
  `AuthenticateHandler`.
* **Saving the password.** If the provider's sign-in page has a password form,
  DotNetBrowser calls `SavePasswordHandler` when the user submits it. To decide
  whether to save the password, see [Saving passwords][guides-passwords].

### Client certificates and smart cards

When the provider asks for a client certificate, for example, one on a smart
card, DotNetBrowser calls `SelectCertificateHandler`, described in
[HTTPS client certificate][guides-client-cert].

### Passkeys and security keys

Web pages in DotNetBrowser can use the WebAuthn API, so a provider can sign the
user in with a passkey or a security key. DotNetBrowser has no .NET API for
this: Chromium and the operating system show the dialogs. What the user can use
depends on the platform:


| Platform | Passkeys on the device | Other options |
|---|---|---|
| Windows | Windows Hello | Security keys, a phone (QR code) |
| macOS | Touch ID, starting with DotNetBrowser 4.2.0 | Security keys |
| Linux | None | Security keys |


The dialogs need a `BrowserView`. In a browser without one, the page's
`navigator.credentials` call stays pending.

On Windows, Chromium passes WebAuthn requests to Windows, which shows its own
dialog. To use a phone, the computer needs Bluetooth.

On macOS, Touch ID needs the `keychain-access-groups` entitlement in the
signature of the main Chromium executable. TeamDev's signature has it. If you
sign Chromium with your own identity, for example, after
[Chromium branding][tutorials-branding], set this entitlement to
`<TeamID>.<BundleID>.webauthn` for the main executable only, and add a
provisioning profile for this bundle ID. Passkeys in iCloud Keychain aren't
available, because Apple gives the entitlement they need only to web browser
apps.

On macOS, Chromium saves the passkeys created with Touch ID in the profile, so
use a regular profile with a permanent
[user data directory][guides-user-data-dir]. Otherwise, the user can't sign in
with them after a restart.

### Limitations

* Google may block sign-in to Google accounts from embedded browsers. For the
  known causes, see [Cannot sign in to Google account][guides-google-signin].
* If your application needs an OAuth token for its own use, for example, to
  call an API on the user's behalf, sign the user in through the system
  browser. [RFC 8252][rfc8252] says that native apps must not use embedded
  browsers for this, and identity providers may block such sign-ins.

[guides-basic-auth]: #proxy-basic-digest-and-ntlm-authentication
[guides-iwa]: #integrated-windows-authentication
[guides-client-cert]: #https-client-certificate
[guides-network-delegate]: https://teamdev.com/dotnetbrowser/docs/guides/gs/network/#http-network-delegate-whitelist
[guides-crx]: https://teamdev.com/dotnetbrowser/docs/guides/gs/extensions/#downloading-crx-from-chrome-web-store
[guides-ext-install]: https://teamdev.com/dotnetbrowser/docs/guides/gs/extensions/#installing-extensions
[guides-user-data-dir]: https://teamdev.com/dotnetbrowser/docs/guides/gs/engine/#user-data-directory
[guides-profile]: https://teamdev.com/dotnetbrowser/docs/guides/gs/profile/#creating-profile
[guides-passwords]: https://teamdev.com/dotnetbrowser/docs/guides/gs/passwords/#saving-passwords
[tutorials-branding]: https://teamdev.com/dotnetbrowser/docs/tutorials/chromium-branding/
[guides-google-signin]: https://teamdev.com/dotnetbrowser/docs/guides/troubleshoot/common-issues/#cannot-sign-in-to-google-account
[ms-sso]: https://chromewebstore.google.com/detail/microsoft-single-sign-on/ppnbnpeolgkicgegkbkbjmhlideopiji
[ms-ca-chrome]: https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-conditions#chrome-support
[rfc8252]: https://www.rfc-editor.org/rfc/rfc8252#section-8.12

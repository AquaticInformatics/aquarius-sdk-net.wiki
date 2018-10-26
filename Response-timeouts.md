The AQUARIUS SDK uses the `JsonServiceClient` class from the [ServiceStack.Client](http://docs.servicestack.net/csharp-client) library as the foundation for making REST API calls.

By default, requests which take longer than 100 seconds to respond will throw a `WebException`. This behaviour is configurable.

A `JsonServiceClient` object has two properties which control the timeout behaviour of web requests:

```C#
public class JsonServiceClient
{
    public TimeSpan? Timeout { get; set; }          // Time until first byte received.
    public TimeSpan? ReadWriteTimeout { get; set; } // Time to read entire response.
    ...
}
```

- `Timeout` defaults to 100 seconds. [SDK 18.7.2](https://github.com/AquaticInformatics/aquarius-sdk-net/blob/develop/ReleaseNotes.md#1872) increased the default `Timeout` period to 3 minutes.
- `ReadWriteTimeout` defaults to 5 minutes.

These two properties control when a [WebException](https://docs.microsoft.com/en-gb/dotnet/api/system.net.webexception?view=netframework-4.7.2) will be thrown. The `webException.Status` property will be set to `WebExceptionStatus.Timeout`.

- If the `Timeout` elapses before a single response byte is received, a `WebException` will be thrown.
- If the first byte is received within the `Timeout` time span, but the `ReadWriteTimeout` elapses before the entire response is read, a `WebException` will be thrown.

The [AquariusSystemDetector](https://github.com/AquaticInformatics/aquarius-sdk-net/blob/develop/src/Aquarius.Client/TimeSeries/Client/AquariusSystemDetector.cs#L62-L63) class overrides these defaults to timeout after 10 seconds with no response, so that the class can quickly determine that a server is offline (and therefore is not responding).

The `JsonServiceClient` class uses the .NET [HttpWebRequest](https://docs.microsoft.com/en-us/dotnet/api/system.net.httpwebrequest.timeout?view=netframework-4.7.2) class for its requests, and its `Timeout` and `ReadWriteTimeout` properties map directly to the same properties of the `HttpWebRequest` class. The `HttpWebRequest` class uses defaults of `Timeout = TimeSpan.FromSeconds(100)` and `ReadWriteTimeout = TimeSpan.FromSeconds(300)`.

## Changing the default timeout periods via configuration files

[SDK Version 18.7.2](https://github.com/AquaticInformatics/aquarius-sdk-net/blob/develop/ReleaseNotes.md#1872) adds the ability to configure the default timeout periods using external configuration settings. This can be useful when the system you are integrating with is responding more slowly than usual. You don't need to change deployed code, just make a configuration change to extend the appropriate timeout period.

- `Aquarius.SDK.FirstByteReceivedTimeout` defaults to 3 minutes.
- `Aquarius.SDK.ReadEntireResponseTimeout` defaults to 5 minutes.
- Both settings take [.NET `TimeSpan`](https://docs.microsoft.com/en-us/dotnet/api/system.timespan.tostring?view=netframework-4.7.2#System_TimeSpan_ToString) string values. eg `00:03:30` is a 3 and half minute `TimeSpan`.

The following configuration locations are examined, in the following order:

<table>
<tr><th>Location</th><th>Example</th></tr>
<tr>
<td>The process environment variables are searched.</td>
<td><pre lang="cmd">
C:\> SET Aquarius.SDK.FirstByteReceivedTimeout=00:02:30
C:\> MySdkTool.exe
</pre></td>
</tr>
<tr>
<td>Search for the <code>AquariusSdkSettings.txt</code> file in the same directory as the entry EXE.<br/>Read name=value lines from the file.<br/>Blank lines and lines starting with # are ignored.</td>
<td><pre>
# 5 minutes until first byte, 10 minutes to read everything
Aquarius.SDK.FirstByteReceivedTimeout = 00:05:00
Aquarius.SDK.ReadEntireResponseTimeout = 00:10:00
</pre></td>
</tr>
<tr>
<td>Search for the <code>AquariusSdkSettings.json</code> file in the same directory as the entry EXE.</td>
<td><pre lang="json">
{
  "Aquarius.SDK.FirstByteReceivedTimeout": "00:05:00",
  "Aquarius.SDK.ReadEntireResponseTimeout": "00:10:00"
}
</pre></td>
</tr>
<tr>
<td>Read app settings from the app.config/web.config file</td>
<td><pre lang="xml">
&lt;appSettings&gt;
  &lt;add key="Aquarius.SDK.FirstByteReceivedTimeout" value="00:05:00" /&gt;
  &lt;add key="Aquarius.SDK.ReadEntireResponseTimeout" value="00:10:00" /&gt;
&lt;/appSettings&gt;
</pre></td>
</tr>
</table>

If no settings are found in any of the configuration locations, the default timeout periods are used.

The configuration settings are resolved once per process. If you make a configuration change, you will need to restart your code to have the new configuration settings take effect.

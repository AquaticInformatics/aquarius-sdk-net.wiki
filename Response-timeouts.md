The AQUARIUS SDK uses the `JsonServiceClient` class from the [ServiceStack.Client](http://docs.servicestack.net/csharp-client) library as the foundation for making REST API calls.

By default, requests which take longer than 100 seconds to respond will throw a `WebException`. This behaviour is configurable.

A `JsonServiceClient` object has two properties which control the timeout behaviour of web requests:

```C#
public class JsonServiceClient
{
    public TimeSpan? Timeout { get; set; }          // Time until first byte received.
    public TimeSpan? ReadWriteTimeout { get; set; } // Time to read entire response stream.
    ...
}
```

- `Timeout` defaults to 100 seconds.
- `ReadWriteTimeout` defaults to 5 minutes.

These two properties control when a [WebException](https://docs.microsoft.com/en-gb/dotnet/api/system.net.webexception?view=netframework-4.7.2) will be thrown. The `webException.Status` property will be set to `WebExceptionStatus.Timeout`.

- If the `Timeout` elapses before a single response byte is received, a `WebException` will be thrown.
- If the first byte is received within the `Timeout` time span, but the `ReadWriteTimeout` elapses before the entire response is read, a `WebException` will be thrown.

The [AquariusSystemDetector](https://github.com/AquaticInformatics/aquarius-sdk-net/blob/develop/src/Aquarius.Client/TimeSeries/Client/AquariusSystemDetector.cs#L62-L63) class overrides these defaults to timeout after 10 seconds with no response, so that the class can quickly determine that a server is offline (and therefore is not responding).

The `JsonServiceClient` class uses the .NET [HttpWebRequest](https://docs.microsoft.com/en-us/dotnet/api/system.net.httpwebrequest.timeout?view=netframework-4.7.2) class for its requests, and its `Timeout` and `ReadWriteTimeout` properties map directly to the same properties of the `HttpWebRequest` class. The `HttpWebRequest` class uses defaults of `Timeout = TimeSpan.FromSeconds(100)` and `ReadWriteTimeout = TimeSpan.FromSeconds(300)`.

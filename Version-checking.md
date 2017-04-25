The [AquariusServerVersion](https://github.com/AquaticInformatics/aquarius-sdk-net/blob/develop/src/Aquarius.Client/TimeSeries/Client/AquariusServerVersion.cs) class includes the `IsLessThan(AquariusServerVersion other)` and `Compare(AquariusServerVersion other)` predicate methods to quickly compare version numbers correctly to determine if a specific version is older or newer.

If your integration needs to adapt its behaviour based on the server version, this class can sometimes help you work around release-specific quirks.

```C#
private static readonly AquariusServerVersion NewApiExistsVersion = new AquariusServerVersion("17.3");
...
if (client.ServerVersion.IsLessThan(NewApiExistsVersion))
{
    // We know we're talking to an older AQTS, which won't have the new API, so don't even try to send the request
    return;
}

// Go ahead and issue the request
var response = new client.PublishClient.Get(new FooRequest());
```
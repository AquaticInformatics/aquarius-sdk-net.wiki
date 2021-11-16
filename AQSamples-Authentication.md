The [AQUARIUS Samples](https://aquaticinformatics.com/products/aquarius/aquarius-samples/) API can be consumed using the SDK in a manner similar to the [AQUARIUS Time-Series](https://aquaticinformatics.com/products/aquarius/aquarius-time-series/) API.

- Your SDK integration will authenticate using an API token, rather than using a set of credentials (username and password).
- Browse to https://yourinstance.aqsamples.com/api and follow the instructions to obtain an API token.

```C#
var client = SamplesClient.CreateConnectedClient("https://myorg.aqsamples.com", "01234567890123456789012345678901");

// Now you can make Samples API requests ...
```

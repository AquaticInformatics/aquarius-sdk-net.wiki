An authenticated client is created by passing a server name and credentials to the `IAquariusClient AquariusClient.CreateConnectedClient(server, user, password)` static method.

```C#
using(var client = AquariusClient.CreateConnectedClient("myserver", "myuser", "mypassword"))
{
    // Make AQTS public API requests here
}
```

The `IAquariusClient` interface implements `IDisposable`, so wrapping it in a `using(...)` statement is the preferred method to ensure proper resource handling. The authenticated session will be deleted by a `DELETE /session` request when the `Dispose()` method is invoked.

If the supplied credentials are not valid, the `CreateConnectedClient()` method will throw an exception.

### Hostname format
The `hostname` string parameter of the `CreateConnectedClient()` method accepts a variety of string formats to specify the AQTS server.
- Supports `http://` and `https://` URL schemes. If no URL scheme is specified, `http://` is used.
- Supports non-standard ports. If no port is specified, the default port for the URL scheme is used.
- Supports dns names, IPv4, or IPv6 addresses.

The above rules mean that the `"myserver"`, `"http://myserver"`, and `"http://myserver:80"` string values are all functionally-equivalent `hostname` parameters values.

### Password encryption
The `CreateConnectedClient()` method will encrypt the password using the server's public key before POSTing the authentication request. While this will prevent the password from being transmitted in plain text over an HTTP connection, the POST request itself is still vulnerable to a replay-attack.

When security is important to your deployment, please install a TLS certificate on your AQTS server and use HTTPS connections to secure all the API traffic.

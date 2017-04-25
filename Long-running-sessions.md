The AQTS authentication model has sessions that expire when:
- A `DELETE /session` request is received (which immediately expires the session)
- Or when 60 minutes have elapsed after the last received request from the session

The recommended usage of the `AquariusClient` class is to wrap it in a `using ()` statement, issue multiple requests within the using block, and allow the `Dispose()` method to automatically delete the session for you.

```C#
using(var client = AquariusClient.CreateConnectedClient("myserver", "myuser", "mypassword"))
{
    var parameters = client.ProvisingingClient.Get(new GetParameters()).Results;
    var methods = client.PublishClient.Get(new MonitoringMethodListServiceRequest()).MonitoringMethods;
    
    Console.WriteLine($"There are {parameters.Count} parameters and {methods.Count} methods.");
}

// Now I'm disconnected from AQTS
```

This approach works fine 99% of the time, and is the preferred way to group multiple requests together, since all requests are made from the same session. Requests would only start to fail with `401 Unauthorized` if more than one hour elapsed between individual HTTP requests, which given the above code structure, is not likely.

### Long-running sessions

Sometimes your code that needs to send REST requests may be very decoupled from the code that creates the `IAquariusClient` connection. Your code may not know  when the last request was issued by the client, so the session may have already timed out. Integration code that is run as part of a Windows Service often ends up being structured like this.

The `IAquariusClient.SessionKeepAlive()` method can be used to solve the the problem of "I don't know whether the session has timed-out already".

```C#
private IAquariusClient _client; // Created elsewhere, at some unknown time

public List<Parameter> GetAllParameters()
{
    using(_client.SessionKeepAlive())
    {
        return _client.ProvisioningClient.Get(new GetParameters()).Results;
    }
}
```

Simply wrap your code inside a `using(client.SessionKeepAlive())` statement, and your session will be guaranteed to be valid before any requests are made. The `SessionKeepAlive()` method will know when the last request was issued, and if too much time has elapsed, it simply re-authenticates using the cached credentials already provided to the `CreateConnectedClient()` method.
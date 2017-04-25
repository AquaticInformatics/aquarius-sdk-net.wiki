Some AQTS requests don't perform their work immediately, but instead quickly queue up a job to be processed by the AQTS Event Processor system. Rather than waiting for the job to be processed, the web service responds quickly with a job identifier, to be used on subsequent REST requests to poll the job status.

How frequently should a client poll the server for the status of a pending job?

### Example: Appending points
Appending points to a time-series using the Acquisition API is the most common example of this pattern.

Consider the following sequence of events:

Client | WebService | Event Processor
--- | --- | ---
Sends `POST /timeseries/{UniqueId}/append` request | | (busy doing other work)
&nbsp; | Validates the POST request data | ...
&nbsp; | Queues job XX on Event Processor | ...
&nbsp; | Sends job XX identifier|
Receives job XX identifier | |
Sends `GET /timeseries/appendstatus/XX` request | |
&nbsp; | Sends job XX.Status=Pending |
Receives job XX status=Pending | | Starts processing job XX
Sends `GET /timeseries/appendstatus/XX` request | | Job XX completes.
&nbsp; | Sends job XX.Status=Completed |
Receives job XX status=Completed | |

### The "annoying toddler" problem: Are we there yet, Dad?

- Are we there yet?
- Dad? Are we there yet?
- Now?
- How about now?
- Dad when will we get there?

It is difficult to write code that polls frequently enough to detect when a job is complete, yet still doesn't overwhelm the system with polling requests coming in too quickly. Your particular client code might only poll once every second, but if tens/hundreds of clients are connected and all of them are polling too fast, the system will still spend a lot of its resources answering these "Are we there yet?" questions, and less time working its way through the event queue backlog.

### Adaptive polling via RequestAndPollUntilComplete()

The `IServiceClient.RequestAndPollUntilComplete()` extension method is available in the SDK to implement "adaptive polling" for you. It starts polling quickly, but increases the duration between polling requests when a job remains pending. The polling interval starts at 50 mSec, and increases by 50% every iteration to a maximum internal of 1 minute.

The end result is that when your system is under light load, the method will quickly return the result of the completed job. But if the system is under heavy load, the method will not overwhelm the system with polling requests.

The `RequestAndPollUntilComplete()` is a generic method which takes a few lambdas:
- a lambda to queue the job and return the initial response containing the new job identifier
- a lambda to poll the status of a job from its identifier
- a predicate that returns true when a job status response indicates it is complete
- A maximum timespan is enforced, throwing a `TimeoutException` if the overall duration is exceeded. The default is 5 minutes, but can be overridden by specifying the optional `maximumElapsedTimeSpan` parameter. An optional cancellation token is also supported.

Here is an example usage for appending points to a time-series:
```C#
var result = _client.AcquisitionClient.RequestAndPollUntilComplete(
    client => client.Post(new PostTimeSeriesAppend {UniqueId = uniqueId, Points = points}),
    (client, response) => client.Get(new GetTimeSeriesAppendStatus {AppendRequestIdentifier = response.AppendRequestIdentifier}),
    polledStatus => polledStatus.AppendStatus != AppendStatusCode.Pending);

if (result.AppendStatus != AppendStatusCode.Completed)
    throw new Exception($"Unexpected append status={result.AppendStatus}");
```
Notes:
- The `AppendStatusCode` enumeration has three possible values: `{Pending, Completed, Failed}`.
- Once an append job is queued, it should never fail. It may take a while to be processed under heavy load, but it should always succeed and end in the `Completed` state. But software bugs can happen, so if something went very wrong during processing, the job will finish in a `Failed` state, requiring operator intervention.
- This is why the correct predicate for "has this job been processed" is `status != Pending` rather than `status == Completed` (which would poll until Timeout for failed jobs).
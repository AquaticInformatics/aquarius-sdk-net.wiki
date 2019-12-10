Yes! Feel free to consume the REST API endpoints of all the AQUARIUS platform products directly.

```sh
$ curl -f -u admin:admin "http://mpappserver/AQUARIUS/Publish/v2/GetGradeList"
```
While our [.NET](https://github.com/AquaticInformatics/aquarius-sdk-net) and [Java](https://github.com/AquaticInformatics/aquarius-java-net) SDKs offer a high-productivty experience to consume our REST APIs, the true interface for each product is its REST API. The SDKs are merely a convenience.

Sometimes a simple `curl` one-liner is absolutely the right choice, 
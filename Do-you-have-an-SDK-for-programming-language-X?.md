```C#
public static bool IsLanguageSupported(string languageName)
{
    return SupportedLanguages.Contains(languageName);
}

private static readonly HashSet<string> SupportedLanguages = new HashSet<string>
{
    "C#",
    "Java",
};
```

Right now, we have the [.NET](https://github.com/AquaticInformatics/aquarius-sdk-net) and [Java](https://github.com/AquaticInformatics/aquarius-java-net) platform SDKs, for the AQUARIUS Time-Series and AQUARIUS Samples products.

The **Examples** repo also has some thinner API wrappers for [Python](https://github.com/AquaticInformatics/examples/tree/master/TimeSeries/PublicApis/Python) and [R](https://github.com/AquaticInformatics/examples/tree/master/TimeSeries/PublicApis/R), but these are not yet full-fledged SDKs.

## What concepts are required to support AQUARIUS Platform products in a different programming language?

The main concepts your own custom integration will need to concern itself with are the same things the SDKs are handling for you automatically:

### 1. Authentication

Each AQUARIUS product supports a slightly different set of authentication mechanisms. You will need to read up on each product's API reference manual how to do that. Look [here for AQTS](https://github.com/AquaticInformatics/aquarius-sdk-net/blob/develop/src/Aquarius.Client/TimeSeries/Client/AquariusClient.cs#L170) and [here for Samples](https://github.com/AquaticInformatics/aquarius-sdk-net/blob/develop/src/Aquarius.Client/Samples/Client/SamplesClient.cs#L65) for relevant authentication examples.

### 2. HTTP request routing

Look at the Swagger UI pages or [the SDK service model classes](https://github.com/AquaticInformatics/aquarius-sdk-net/tree/develop/src/Aquarius.Client/TimeSeries/Client/ServiceModels) to see how URLs and query parameters are mapped to individual requests and property values.

### 3. JSON serialization

Consult each product's REST API Reference guide to see the particular JSON serialization requirements. (Surprise! Date formats can be tricky!)

[This code here](https://github.com/AquaticInformatics/aquarius-sdk-net/blob/develop/src/Aquarius.Client/TimeSeries/Client/ServiceStackConfig.cs#L44) enscapsulates most of the known AQTS JSON quirks, with [unit tests](https://github.com/AquaticInformatics/aquarius-sdk-net/blob/develop/src/Aquarius.Client.UnitTests/TimeSeries/Client/JsonSerializationTests.cs) to confirm correct behaviour. Your SDK has unit tests too, right? Right.

### 4. Error handling

And finally, your integration should understand how to detect successful (Any 2xx status, not just 200) vs failed requests, and how to report any failures in a useful manner.
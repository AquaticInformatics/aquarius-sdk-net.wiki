Nope.

# Not ever.

It's a reasonable question to ask ("Can I trust the SDK?"). So this page exists to explicitly answer that question and build your trust.

The SDK [[Service Models]] are a 1:1 representation of every API request and response property. Nothing more. Nothing less.

They simply exist to map the JSON text streams to/from .NET or Java objects, so that your code never needs to worry about JSON serialization quirks at all.

The SDK has [unit tests](https://github.com/AquaticInformatics/aquarius-sdk-net/blob/develop/src/Aquarius.Client.UnitTests/TimeSeries/Client/JsonSerializationTests.cs) in place which catch many errors before they make it into a released build.
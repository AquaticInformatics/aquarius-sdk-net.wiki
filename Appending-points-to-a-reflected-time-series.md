Appending points to a reflected time-series is very similar to [appending points to a basic time-series](./Appending-points-to-a-basic-time-series), with the following additions:

- The `Points` request parameter is a collection of `ReflectedTimeSeriesPoint` objects, instead of `TimeSeriesPoint` objects.
- The `TimeRange` request parameter **is required**, to define the `Interval` being replaced.
- All the points in the `Points` request parameter must be within the `TimeRange` value, or the request will be rejected.
- All existing points contained within the interval will be replaced by the `Points` being appended.
- Reflected points have an optional `GradeCode` property
- Reflected points have an optional `Qualifiers` property

## Remember: `TimeRange.End` is the first time outside the time range!

`TimeRange.Start` <= `Points` < `TimeRange.End`

The `TimeRange` property is a [NodaTime.Interval](http://nodatime.org/1.3.x/api/NodaTime.Interval.html) value, which is defined as including the `Start` instant, **but excluding the `End` instant.**

```C#
var points = new List<ReflectedTimeSeriesPoint>
{
    // World Water Day is March 22nd of every year. 2017 was the 24th celebration
    // Append two "World Water Day" points, one from 2016 and one from 2017
    new ReflectedTimeSeriesPoint { Time = Instant.FromUtc(2016, 3, 22, 0, 0, 0), Value = 23},
    new ReflectedTimeSeriesPoint { Time = Instant.FromUtc(2017, 3, 22, 0, 0, 0), Value = 24},
};
var timeRange = new Interval(
    points.First().Time.GetValueOrDefault(),
    points.Last().Time.GetValueOrDefault()    // Oops! TimeRange.End is wrong!
);

var request = new PostReflectedTimeSeries { UniqueId = uniqueId, Points = points, TimeRange = timeRange });
var response = _client.Post(request); // This request will throw a 4xx error
```

Setting an incorrect `TimeRange.End` value is a very common mistake made when appending to reflected time-series.

The above code looks like it should append a two points to the reflected time-series. But the request fails with a `400` error status, with a message of `The input data contains points outside of the target time range`.

The solution is to add one system tick (100 nano seconds) to the `TimeRange.End` value, so that all the `Points` are completely within the `TimeRange`.

```C#
var timeRange = new Interval(
    points.First().Time.GetValueOrDefault(),
    points.Last().Time.GetValueOrDefault().PlusTicks(1) // Now the End value is one Instant beyond the last point
);
```



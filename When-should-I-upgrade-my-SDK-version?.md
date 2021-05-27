Each version of the SDK is deployed on NuGet, and remains available in perpetuity.

## Typically, your integrations can just keep using the same SDK version, forever

In general terms, once you have written an integration using a specific version of the SDK, and once your integration is working as desired, you won't need to update your SDK version just because a new version is released.

You can just leave you integration as-is, and get on with other tasks, confident that your integration will keep working.

The AQUARIUS product teams work hard to extend the API surface with new functionality, without breaking existing API consumers.

## When is an SDK version upgrade required?

There are a few scenarios where you may need to upgrade the SDK version consumed by your integration:

### 1 - New API functionality has been added to a product

This is by far the most common reason to upgrade to a newer SDK version.

Each new release of AQUARIUS Time Series or AQUARIUS Samples might extend the API surface, and a new SDK is release which contains all the new requests and responses, and any new request parameters or response properties that were added.

If you need your integration needs to make use of newly added API functionality, then you will need to upgrade the SDK version consumed by your integration.

### 2 - A breaking API change was made in the AQUARIUS Time Series or AQUARIUS Samples product.

This is more rare, but sometimes is unavoidable.

If your integration was using a API request/response that was broken by a newer version of the product, then your integration will stop working correctly (typically receiving a 4xx or 5xx HTTP status code, thrown as a [WebServiceException](./Error-Handling)).

You will need to upgrade the SDK version, and modify your intergration to use the updated request/response models.

### 3 - A bug within the SDK itself was fixed.

While also rare, these do occur occassionally, typically around some trickier bits of JSON serialization logic.

The SDK doesn't contain much standalone code, but there is a bit of code to configure the JSON serialization and handle authentication. And while that code has some unit tests to confirm basic functionality, bugs are always possible.

If that SDK code has a bug and is fixed, and if your integration was affected by the bug, then you will need to upgrade your SDK version. You likely won't need to update your integration code, you'll need to consume the newer SDK version.

## I've upgraded my AQTS version. Should I upgrade my SDK version too?

You typically don't have to upgrade the SDK version, unless your integration needs to make use of new API functionality.

You can, of course, choose to always upgrade the SDK version consumed by your integration to match the new AQTS version. But strictly speaking, you are not required to upgrade.
The Publish API will report URLs to location or visit attachments.

- The `GET /GetLocationData` response includes an `Attachments` collection, for all location attachments.
- The `GET /GetFieldVisitsData` and `GET /GetFieldVisitDataByLocation` responses include an `Attachments` collection, for all visit attachments.

Each `Attachment` object has some relevant properties:

| Property | Description |
|---|---|
| `Url` | A URL, relative to the Publish API endpoint, which can be downloaded via a regular HTTP GET request. |
| `Filename` | The uploaded filename, which may contain a directory path. Use this filename as the suggested filename when you download the file. |
| `AttachmentType` | The type of attachment, automatically determined by AQTS.<br/><br/>One of `Image`, `Video`, `Audio`, `Pdf`, `Xml`, `Text`, `Binary`, `Zip`, `LoggerFile`, `GeneratedReport`, `Csv`, `FieldDataPlugin`, `AquaCalc`, `Swami`, `FlowTracker`, `HFC`, `ScotLogger`, `SonTek`, or `WinRiver`.|
| `AttachmentCategory` | The user-selected attachment category.<br/><br/>One of `None`, `LocationPhoto`, `Notes`, `Site`, `Channel`, `Measurement`, `CrossSection`, `Inspection`, `InventoryControl`, `LevelSurvey`, or `Report`. |
| `GpsLatitude`<br/>`GpsLongitude` | For `Image` or `Video` files, the latitude/longitude values extracted from the image metadata. This can be useful to overlay attachment images on a map. |

## How to download the attachments from the URL

The attachment byte content can be retrieved from the `URL` property as a regular HTTP GET request. The `IServiceClient` interface from the SDK has some convenient methods to make this easy.

```C#
public void DownloadAttachment(string destinationFolder, Attachment attachment)
{
    using (var httpResponse = Client.Publish.Get<HttpWebResponse>(attachment.Url))
    {
        // Removes any original path stored in AQTS when the file was uploaded
        var path = Path.Combine(destinationFolder, Path.GetFileName(attachment.FileName));

        var actualBytes = httpResponse.GetResponseStream().ReadFully();

        File.WriteAllBytes(path, actualBytes);
    }
}
```
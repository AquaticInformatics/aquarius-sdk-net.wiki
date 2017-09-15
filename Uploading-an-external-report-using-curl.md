AQTS 2017.3 adds support for uploading externally-generated reports to your AQTS app server. This will allow your users to view reports within AQUARIUS, and will allow AQUARIUS WebPortal to synchronize these reports for public distribution.

AQTS 2017.3 also adds support for HTTP Basic Authentication.

These two new features can be used together, to allow you to upload external reports using a single `curl` command line.

### The `POST /locations/{LocationUniqueId}/attachments/reports` Acquisition request

The bare minimum information required to attach an external report is:
- The unique ID of the location to which the report is attached. The uploaded report will belong to the specified AQUARIUS location. You can discover the unique ID of the location in the Location Manager details panel.
- A title for the report. This title will be displayed to AQUARIUS (and WebPortal) users.
- The actual report file content. You can attach PDF, JPG, PNG, CSV, or HTML report files.

### Uploading the file via `curl`

Here is a `curl` command line to upload a PDF with a title of "Monthly Rain Forecast" to a location.

```sh
$ curl -f -u username:password -F "upload=@folder/MonthlyRainForecast.pdf" -F "Title=Monthly Rain Forecast" "http://yourserver/AQUARIUS/Acquisition/v2/locations/b27e626564e241098897cbd4ea47aab5/attachments/reports"
```
- `-f` tells curl to fail if it does not receive a `2xx` HTTP status response.
- `-u username:password` sets the AQUARIUS credentials using HTTP Basic Authentication.
- `b27e626564e241098897cbd4ea47aab5` is the unique ID of the target location.
- `-F "upload=@folder/MonthlyRainForecast.pdf"` is the path to the file to upload. (Note that the path starts with `@`)
- `-F "Title=Monthly Rain Forecast"` sets the **Title** property of the request
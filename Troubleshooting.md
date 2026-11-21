# Troubleshooting

**No place names or altitude, or an "unauthorized" error from GeoNames**
- Use your GeoNames *user name*, not your e-mail, in `Settings`.
- New accounts must activate the free web service: sign in at geonames.org, open `Manage Account` and click the `Free Webservice` activation link.
- To test the account in a browser, open `http://api.geonames.org/findNearbyPlaceNameJSON?formatted=true&lat=47.3&lng=9&username=YOURUSERNAME`. A description of a place (Churzegg) means it works; an error message says what is wrong.
- Settings live in `database.sqlite` in `%APPDATA%\GeoTagNinja`. Open it with DB Browser for SQLite if you want to look for stray spaces in the user name.

**The map is blank, or WebView2 is missing**
Install the [WebView2 runtime](https://go.microsoft.com/fwlink/p/?LinkId=2124703) (mostly a Windows 7 matter). Some antivirus programs that inspect embedded pages can crash the app on its first start; it should be fine afterwards. If a street map shows "Unauthorized" tiles, switch to another map layer.

**A file's data does not show, or reading and saving fail now and then**
Move the file to a simple folder such as `C:\temp` and give it a plain name (no accents or unusual characters). That is an ExifTool limitation. Paths of 260 characters or more work only with ExifTool 13 or newer (GTN installs it) and when Windows has `LongPathsEnabled`.

**A file will not save**
Another program probably has it open. Close it and retry. If ExifTool reports a file as not found, GTN retries it.

**Dates or time zones look wrong**
Files store a time offset (`+01:00`), not a time zone, so GTN cannot tell which zone it was. The time zone box starts blank; pick one or use `Get from Web`. Changing only the time offset gives a "nothing has changed" warning for the XMP sidecar, because XMP has no `OffsetTime` tag.

**Keywords and place names disagree**
See [Settings](Settings-&-Custom-Rules#keywords-and-the-location). GTN only touches keywords it can be sure of.

**Where are the logs?**
`logfile.txt` in `%APPDATA%\GeoTagNinja`.

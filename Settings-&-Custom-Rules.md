# Settings & Custom Rules

Open `Settings` > `Settings`. Changed controls turn bold until you press `OK`. `Import` / `Export` back up your settings, custom rules, favourites, `Edit File(s)` templates and field history, and Batch Rename presets (window layout is deliberately left out). `Reset to Defaults` restores the defaults.

Settings are kept in `database.sqlite` in `%APPDATA%\GeoTagNinja`.

The form has these tabs: `Application`, `GeoNames Settings`, `File Options`, `Custom Rules` and `Custom City Assignment Logic`.

## Application and GeoNames

| Setting | What it does |
| --- | --- |
| Startup folder | The folder the app opens in (new installs: Pictures). There is also an option to reopen the last used folder. |
| GeoNames user name | Needed for place names, altitude and the map search's first stage. Only the user name is used, never the e-mail. It is masked; tick `Show Username` to see it. The free web service must be activated on the GeoNames account. |
| Language | Needs a restart. Strings missing from a translation fall back to English. Until you choose a language, GTN follows your Windows display language if it is at least 80% translated, otherwise English. |
| Try to use the GeoNames language setting | Part of the `GeoNames Language Settings` group; check the in-app wording, as this page does not describe it in detail. |
| Show this many toponym options / in the radius [km] | How many place-name choices are offered. GTN searches a small radius first, then a larger one. Setting the count to 1 skips the list of choices. |
| Only display API data filtered to "Populated places" (`fcode=PPL`) | Not recommended; it narrows what GeoNames returns. |
| Do Not Download Altitude Values from API | `Get from Web` then leaves altitude alone. |
| Use Imperial (Feet) for Altitude | Altitude is shown and typed in feet. Files always store metres; GTN converts on read and on write. |
| Replace blank City, State, Sublocation values with: | Fills empty values with the text you give (handy for spotting blanks in other tools). |
| Set Map to 0/0 if no GeoData | Off by default. Moves the map to 0/0 when the selected file has no coordinates. Usually not recommended. |
| Always Re-centre map / Retain map zoom level between clicks | Map behaviour. |
| The "Remove Geodata" function also removes TimeZone Offset | Off by default. |
| Keep keywords in step with the location | On by default. See [below](#keywords-and-the-location). |
| Do Not Change File's Modified Date When Saving | Off by default. Uses ExifTool's `-P`, so a photo keeps the date it had instead of the date of the save. Not applied to an extension that has `Reset Image File DateTime to CreateDate` ticked. |
| Use Dark Mode / map colour mode | Dark UI and a pale dark map. New users follow Windows' app mode. |
| Check for pre-release updates | Include betas in update checks. |
| After an update, show what has changed | On by default. |
| Show video files (experimental) | See [Video files](#video-files-experimental). |
| Path to ffmpeg | Optional; only for video thumbnails. |

## File Options

These are set **per file extension**, with separate defaults for RAW and non-RAW files.

| Setting | What it does |
| --- | --- |
| Process the Image File itself | Write the metadata into the image. Untick it for RAW files to leave the RAW untouched and write only the `.xmp` sidecar. |
| Add/Overwrite Sidecar XMP | Write an `.xmp` sidecar next to the file (mainly for Adobe workflows; on by default for RAW). |
| Reset Image File DateTime to CreateDate | Sets the file's own date to the EXIF create date. On by default for RAW. |
| Do NOT Make a `xxx_original` Backup | Saves overwrite without ExifTool's `_original` backup copy. |

If neither the image nor the sidecar is to be written, saving shows an error. See [file interactions](Technical-Description-of-File-interactions) for how RAW and XMP data interact.

## Custom Rules

GeoNames does not return a "City". It returns `AdminName1` to `AdminName4` and a `ToponymName`, and countries use those levels differently. GTN therefore decides, per country, which one becomes the **City**, **State** and **Sublocation**.

### Built-in logic (`Custom City Assignment Logic` tab)

Each country has one entry saying which level is the city: `AdminName1`, `AdminName2`, `AdminName3`, `AdminName4`, or `Undefined`. The defaults are:

- `AdminName1`: LIE, SMR, MNE, MKD, MLT, SVN
- `AdminName2`: ALA, BRA, COL, CUB, CYP, DNK, FRO, GTM, HND, HRV, ISL, LUX, LVA, NIC, NLD, NOR, PRI, PRT, ROU, SWE
- `AdminName3`: AUT, CHE, CHL, CZE, EST, ESP, FIN, GRC, ITA, PAN, PER, POL, SRB, SVK, USA, ZAF
- `AdminName4`: BEL, DEU, FRA, GUF, GLP, MTQ
- everything else: `Undefined`

For a country with an assigned level, the City is that `AdminName`, the Sublocation is the `ToponymName` (blank if it equals the city) and the State is `AdminName1` (for the `AdminName1` countries the State is blank). For `Undefined` countries the City is the `ToponymName`, the State is `AdminName1` and the Sublocation is blank. You can change any entry or reset them all.

### Your own rules (`Custom Rules` tab)

A rule says: *for this country, if this GeoNames field `Is` / `Contains` / `StartsWith` / `EndsWith` this text, then set this target (`State`, `City` or `Sublocation`) to this outcome.* Matching ignores upper/lower case.

- Fields you can test: `AdminName1` to `AdminName4`, `ToponymName`. A field GeoNames left empty is never matched.
- Outcomes: one of those fields, `Null (empty)`, or `Custom` with a text of your own.
- Every drop-down and the text box in the middle need a value; a `Custom` outcome also needs its text. A row with outcome `Custom` and no text is deleted when you save.
- Rules run in the order listed, so a later rule overwrites an earlier one that set the same target.
- By default the rules apply only to countries without a built-in assignment (`Undefined`). Tick `Include "Predetermined" countries` to apply them on top of the built-in logic too.
- `Stop processing rules after first Country+Target match`: when ticked, once a rule has set a target (`State`, `City` or `Sublocation`) later rules for that same target are skipped, so the first match wins. When unticked, later rules can override it.
- If no rule has set a target, the value from the built-in logic is used (State = `AdminName1`, City = `ToponymName`, Sublocation = blank).
- There is no AND/OR logic and none is planned; it would get complicated quickly.

Custom rules are applied whenever GTN turns a GeoNames answer into City/State/Sublocation (`Get from Web` in the main window, `Edit File(s)` and `Manage Favourites`). They are part of `Import` / `Export`.

Illustrative examples (the field values are made up; check what GeoNames returns for your place):

- Replace a sublocation with your own text: country `GBR`, field `ToponymName`, `Is`, `Some Long Locality Name`, target `Sublocation`, outcome `Custom`, text `Locality`.
- Use a different level as the state: country `GBR`, field `AdminName2`, `Contains`, `shire`, target `State`, outcome `AdminName2`.

## Keywords and the location

Keywords added by Adobe Bridge and similar tools carry no marker saying which are place names, so GTN only touches keywords it can be sure of. With `Keep keywords in step with the location` on, saving a changed or removed location replaces keywords that are *exactly* the photo's old country (also its code and other spellings), state, city or sublocation, plus its `geo:lat=` / `geo:lon=` keywords, with ones for the new location. `Remove all location data` removes them. In `Edit File(s)` the keyword list updates as soon as you leave a location field, so you can correct it before saving. With the setting off, nothing in the keywords follows the location. Keywords you edit by hand are written to both `IPTC:Keywords` and `XMP-dc:Subject`, one entry per keyword (a keyword with a comma stays one keyword).

## Video files (experimental)

`Show video files (experimental)` is off by default. When on, MP4, MOV and similar clips are listed after you reopen the folder, with the location and dates they carry. A video's location and descriptive details (title, caption, keywords, place names, rating, written as XMP, which not every player shows) can be saved and its location removed. Dates cannot be written to a video yet: a date change is skipped with a message and the other files in the same save are written normally. Thumbnails and previews use Windows' own thumbnail; set `Path to ffmpeg` (the file or its folder) to cover every codec, including HEVC from phones. The box is red if nothing is there.

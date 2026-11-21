# Technical Description of File interactions

How GeoTagNinja reads and writes metadata, in semi-technical terms. For contributors, the repository's `architecture-values.md`, `development-notes.md` and `project-layout.md` go deeper.

## Where the data lives

Media files carry metadata in several blocks: **EXIF**, **IPTC**, **XMP**, and (for some formats) **QuickTime** atoms. ExifTool also offers **Composite** tags, calculated from others. The same fact (a caption, a lens, a place name) can sit in more than one block, and the blocks can disagree, especially after Adobe software has touched the file. Some things have no single tag: coordinates span several GPS tags, and a time zone has no tag at all, only an offset such as `+01:00`.

GTN uses Phil Harvey's [ExifTool](https://exiftool.org/) for all of it. The app ships ExifTool 13.x as a zip and unpacks it into `%APPDATA%\GeoTagNinja` on first start (or when the installed copy is older). A newer copy installed by the online update is never downgraded. ExifTool 13 is needed for paths of 260 characters or more.

## Reading

1. Selecting a folder creates one `DirectoryElement` per file. A long-running ExifTool process (`-stay_open`) does the reads, so there is no start-up cost per file. Large folders stream in, with progress on the status bar and taskbar; `Esc` cancels.
2. ExifTool is asked for the tags GTN knows about (`-G -args -struct`, with the tag list in `SourcesAndAttributes`). Lists such as keywords come back as `[a,b,c]` and are split correctly, so a keyword containing a comma stays one keyword.
3. Raw tag strings pass through one parser, then a per-attribute clean-up (`TagsToModelValueTransformations`), then a typed parse. The result is a typed value (date, number, text, keyword list), not text. Text only appears again at the edges: on screen, on the clipboard, or in an ExifTool argument, each formatted for its purpose. Numbers are always rendered with `.` as the decimal separator, whatever your regional settings.
4. Optional `.xmp` sidecars are read too and merged. **When a sidecar and the RAW file disagree, the sidecar wins**, because a difference should only exist when the user chose not to overwrite the RAW.
5. GPX/KML track files are read by the same parser (ExifTool turns the track into a sidecar-like table first), so a coordinate means the same whether it came from a photo or a track.
6. Altitude is held in your display unit (feet if you chose imperial) and is converted back to metres on write. A `GPSAltitude` from GeoNames is metres.
7. Video files (if enabled) are read the same way. A video's dates come from QuickTime tags: `CreateDate` is UTC, while `CreationDate` is local wall-clock time.

## Edits are staged, not written

Each attribute can hold up to four versions, newest first:

| Version | Meaning |
| --- | --- |
| `Stage3ReadyToWrite` | queued to be written to the file |
| `Stage2EditFormReadyToSaveAndMoveToWriteQueue` | accepted by the edit form |
| `Stage1EditFormIntraTabTransferQueue` | an edit in progress in the form |
| `Original` | what was read from the file |

The value you see is the newest version that exists. Files with pending edits show in red. Nothing touches the disk until you save (`Ctrl+S`, the save button, or by confirming when you change folder). An attribute can also be marked for deletion, which removes the tag on the next write and shows as blank straight away.

## Writing

Saving runs the `Stage3ReadyToWrite` values back through the reverse of the read, formatted for ExifTool, one `exiftool` run per batch of files.

- **Blank values** are written as empty (deleting the tag). The `-` shown for blanks in the app is never written.
- **Keyword lists** are written as one `-Tag=item` argument per keyword, to both `IPTC:Keywords` and `XMP-dc:Subject`. An empty list deletes both.
- **Text fields** on `Edit File(s)` (caption, headline, copyright and so on) go to IPTC and XMP, and to EXIF where an equivalent tag exists. IPTC has length limits (for example 64 characters for `Object Name`, 2000 for the caption); ExifTool truncates the IPTC copy with a warning. The XMP copy is complete, and GTN reads XMP first.
- **Location keywords** follow the location when `Keep keywords in step with the location` is on (see [Settings](Settings-&-Custom-Rules#keywords-and-the-location)).
- **Per-extension options** decide whether the image itself is written, whether an `.xmp` sidecar is written, and whether the file's own date is reset to the create date. For RAW files with `Process the Image File itself` off, only the sidecar is written. `Rating` is always sent back to a RAW file that is saved, because some cameras write `Rating=0` and Adobe Bridge then ignores the XMP rating.
- **Backups**: ExifTool leaves an `xxx_original` copy next to each file unless `Do NOT Make a xxx_original Backup` is ticked.
- **Modified date**: with `Do Not Change File's Modified Date When Saving`, ExifTool runs with `-P` so the file's modified date is kept.
- **Time offset only**: XMP has no `OffsetTime` tag, so changing only the offset gives a "nothing has changed" warning for the sidecar.
- **Videos** can have location and XMP descriptive details written; dates cannot be written yet and are skipped with a message while the rest of the save carries on.
- **Retries**: files ExifTool reports as not found are retried.

## Other files GTN keeps

All in `%APPDATA%\GeoTagNinja` unless noted:

| File | Contents |
| --- | --- |
| `database.sqlite` | Settings, custom rules, custom city logic, favourites, favourite folders, templates, field history and Batch Rename presets |
| `thumbnailcache.sqlite` | Cached thumbnails (safe to delete) |
| `logfile.txt` | The log, useful for bug reports |
| `exiftool.exe` and `exiftool_files\` | The unpacked ExifTool |

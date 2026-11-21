# GeoTagNinja

GeoTagNinja (GTN) is an open-source photo geotagger for Windows. It reads and writes metadata through [ExifTool](https://exiftool.org/), so if ExifTool can read or write a file, GTN usually can too. It has a built-in map, edits coordinates, country, state, city, sublocation, altitude, time zone and many other tags, and can fetch place names and altitude from GeoNames.

> This wiki describes the `master` branch. A few things below may not be in the latest release yet. The in-app Help (`F1`) is always the best match for the version you run.

## Pages

- [Settings & Custom Rules](Settings-&-Custom-Rules)
- [Technical Description of File interactions](Technical-Description-of-File-interactions)
- [Keyboard Shortcuts](Keyboard-Shortcuts)
- [Troubleshooting](Troubleshooting)

## Requirements

- Windows 7 or later, x64. (Support for Windows 7 is due to end in early 2027, when the UI moves to Avalonia. Existing builds stay on GitHub.)
- WebView2, which draws the map. It ships with Windows 10 and later; on Windows 7 install it from [Microsoft](https://go.microsoft.com/fwlink/p/?LinkId=2124703).
- A free [GeoNames](https://www.geonames.org/) account for place names and altitude. Only the **user name** is used (not your e-mail). After registering and confirming the e-mail, open your `Manage Account` page and activate the free web service.
- The map's search box needs no registration. It tries GeoNames, then Photon, then Nominatim (the last two find street addresses). The old ArcGIS API key is no longer needed.

ExifTool is bundled. On first start GTN unpacks it into `%APPDATA%\GeoTagNinja` and keeps it up to date. `Help` > `About` shows the version in use.

## Installing

Download the `.msi` from the [latest release](https://github.com/nemethviktor/GeoTagNinja/releases/latest) (click `Assets` if they are hidden). The installer is unsigned, so SmartScreen will warn you; run it anyway if you are happy with the open source code. Make backups of photos you care about. There is no warranty.

## First steps

1. Open `Settings` and enter your GeoNames user name.
2. Type or browse to a folder at the top of the window (`Backspace` goes up one level). The folder tree (`View` > `Folder tree`, `Ctrl+B`) is an alternative.
3. Select one or more photos. The window has three main areas: the file list (`Details` or `Thumbnails`, from the `View` menu), the map, and the preview/metadata panel.
4. Give the photos a location: drag the map marker, long-press a point on the map, search in the map's search box, or type coordinates under the map.
5. Press `Get from Web` to fill in country, state, city, sublocation and altitude.
6. Save with `Ctrl+S`. **Nothing is written to your files until you save.** Edited files are shown as pending in the list.

## Everyday features

- **Edit File(s)** (`Ctrl+Enter`, double-click or the toolbar): tabs for Location, dates, Categories/Keywords, Source/Description and Contact. The `...` buttons next to text fields insert from or copy to other fields and remember recent values. `Load from Template...`, `Save as Template...` and `Load from Image...` move chosen values around.
- **Copy and paste location data** between photos: `Ctrl+Shift+C` and `Ctrl+Shift+V`.
- **Favourites**: save places, grouped by country/state/city. A favourite with a radius and `Auto Assign` labels photos taken near it automatically.
- **GPX / KML**: import a track and match photos by time (preview it on the map first), or export the photos' positions as a track.
- **Batch Rename** (`Ctrl+Shift+R`): rename, move or copy many files from a pattern, with presets and a preview. XMP sidecars follow.
- **Flat Mode** (`File` menu): load all subfolders of the current folder at once.
- **Remove all location data** from the selected files.
- **Video files** (experimental, off by default): listed with their location and dates; location and descriptive details can be saved. See [Settings](Settings-&-Custom-Rules).
- **Dark Mode** and a choice of map layers; about 25 languages through [Weblate](https://hosted.weblate.org/engage/geotagninja/).
- **Command line**: `GeoTagNinja.exe -f "C:\Pics"` starts in a folder. `--collection=<list.txt>` starts in Collection Mode (one file path per line; it works with the Lightroom Classic plug-in "Run Any Command"; see the README).

## Demo

A roughly 15-minute [YouTube video](https://youtu.be/ulP1ZG7mH-I) from the August 2022 release still covers the basics, though the app has grown a lot since.

## Questions and bugs

- Bugs and feature requests: the [Issue tracker](https://github.com/nemethviktor/GeoTagNinja/issues) (or `Help` > `Bug Report`). Please give your Windows version and language/region, what you did, and the full path of the photo if it concerns reading or writing. Attach the photo if it is not sensitive.
- Questions: [Discussions](https://github.com/nemethviktor/GeoTagNinja/discussions).
- Read the [README](https://github.com/nemethviktor/GeoTagNinja#readme) first.

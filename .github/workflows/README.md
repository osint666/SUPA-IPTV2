# SUPA IPTV — expanded functional foundation

## Implemented in this version
- Home dashboard routes to its own sections.
- Live TV, Sports, Movies, Series, EPG, Favourites, History, Local Media and Settings screens.
- M3U playlist import from URL and Android document picker.
- Basic M3U metadata parsing: `tvg-name`, `tvg-logo`, `group-title`.
- Channel grouping/filter chips.
- Local SQLite storage for imported media, favourites and playback history.
- XMLTV import from URL and file, with programme parsing and local storage.
- Android Storage Access Framework folder picker for local/USB media browsing.
- Media3 ExoPlayer playback screen for supported stream and local URI formats.
- Android TV launcher intent and focusable/clickable Compose controls.
- GitHub Actions workflow for debug APK builds.

## Current limitations / next refinements
- Channel logo URLs are parsed, stored and displayed when the remote image can be loaded.
- Sports section currently filters group names containing "sport"; playlist group naming varies.
- EPG records are imported and stored; mapping `tvg-id` to XMLTV channel IDs and a timeline grid is the next EPG refinement.
- Local folder picker browses files in the selected folder (not recursive folder traversal). USB access depends on Android box firmware and whether the device exposes the drive through the system picker.
- M3U parsing handles common EXTINF entries; unusual playlist extensions and authentication schemes may need additional support.
- Series grouping is basic: playlist entries marked with series-like group names are categorized; full season/episode parsing is a later refinement.
- The project has not been compiled on a real Android SDK in this environment. Run the GitHub workflow and share any build log errors for correction.

## Build
1. Create a GitHub repository.
2. Upload the contents of this folder to its root.
3. Confirm `.github/workflows/build.yml` is present.
4. Open Actions → Build SUPA IPTV APK → Run workflow.
5. Download the `SUPA-IPTV-debug-apk` artifact from the successful run.
6. Extract the artifact ZIP and install `app-debug.apk`.

## Package
`com.supaiptv.app`

Only import streams and media you are authorized to access.

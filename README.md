# Poweramp Recap

A free, privacy-first web app that turns your Poweramp listening history into a shareable, Wrapped-style recap. Analyze `.poweramp-backup` or `.zip` files, explore your library, and export HD recap slides—all in your browser.

> **Languages:** Español, English, Português, Français, Deutsch, and Italiano. The app selects a supported browser language automatically; otherwise it defaults to English. Your selection is saved in your browser.
>
> **Web app:** [Poweramp Recap on GitHub Pages](https://darwinvelasco0505-boop.github.io/poweramp-recap/) — GitHub Pages is configured from `main`; the initial build may take a few minutes.

## Privacy

- Your backup is processed locally in your browser. The backup file is not uploaded to a server.
- Optional artwork, track metadata, and audio previews are requested from Deezer and Apple/iTunes. Those requests may include artist and track names; internet access is required for this feature.
- The app stores your preferences and customizations in your browser's `localStorage`.
- No account is required.

## Features

### Six languages

- Choose between **Español, English, Português, Français, Deutsch, or Italiano** from the language selector in the header.
- Your language preference is saved locally in `localStorage`.
- If your browser language is not supported, the app defaults to English.

### Analyze your backups

- **Single backup:** Analyze a `.poweramp-backup` or `.zip` archive.
- **Combine backups:** Add play counts from older backups to a current backup. You can also export a merged `.poweramp-backup` that keeps the current backup's settings and playlists.
- **Compare backups:** Compare an older backup with a newer one to see the plays added during that period.

### Eight interactive recap slides

1. **Global summary:** Total plays, played tracks, artists, track-duration totals, and the activity date range when dates are available.
2. **Top artist:** Your most-played artist, play share, and their most-played track.
3. **Top five artists:** Ranked artists and their share of your total plays.
4. **Top track:** Your most-played song and its duration-based play total.
5. **Top five tracks:** Your most-played songs, with controls to exclude tracks.
6. **Top playlists:** Your most-played playlists and their leading tracks.
7. **Musical profile:** Listener archetype, Top 3 concentration, average plays per track, and audio-format breakdown.
8. **Share poster:** A customizable 9:16 poster with five color themes, optional name and year, and PNG export.

Slides and the poster can be downloaded as PNG images in HD.

### Explore and customize

- **Artwork and previews:** Fetch artist photos, album covers, and 30-second previews from Deezer and Apple/iTunes. You can also use custom images.
- **Cleanup studio:** Merge duplicate artist names, group collaborations, hide artists, and exclude tracks.
- **Track explorer:** Search, filter, and sort tracks; review duration × play-count calculations; and enter custom durations in `mm:ss` format.
- **Technical inspector:** Inspect files and SQLite tables found in a backup and copy a JSON report.
- **Demo mode:** Try the recap with sample data without selecting a backup.

## How to use

1. In Poweramp, export a backup using **Settings → Export Settings/Data**.
2. Open Poweramp Recap in a supported browser.
3. Select your `.poweramp-backup` or `.zip` file, or choose **Combine** or **Compare**.
4. Browse the recap and download slides or the share poster as PNG files.

### Importing a merged backup

> **Keep a copy of your current backup before importing.**

1. In Poweramp, open **Settings → Import Settings/Data**.
2. Select the generated `poweramp-fusionado-YYYY-MM-DD.poweramp-backup` file.
3. Deselect all import options and select only **Ratings / Track Statistics**.
4. Import the backup.

## How it works

Poweramp stores track statistics in the `lists-export` SQLite database inside `.poweramp-backup` archives. Poweramp Recap reads the archive in the browser with [JSZip](https://stuk.github.io/jszip/), queries SQLite with [sql.js](https://sql.js.org/), and renders PNG exports with [html2canvas](https://html2canvas.hertzen.com/).

**About listening-time totals:** The app calculates track duration × play count for tracks with a known duration. This is a duration-based total, not a measurement of the exact time each track was played. Tracks without a known duration are excluded until a duration is provided or retrieved.

## Disclaimer and license

Poweramp Recap is an independent community project and is not affiliated with or endorsed by Poweramp or Max MP. Keep a copy of your original backups, especially before importing a merged backup.

Released under the **MIT License**. Bug reports and pull requests are welcome.

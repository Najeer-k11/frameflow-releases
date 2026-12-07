# FrameFlow

![FrameFlow: a local media player with torrents](screenshots/banner.png)

**A media player for Android that plays almost anything you throw at it.** FrameFlow plays the
videos on your phone and direct links (HTTP, HLS and DASH), decodes the audio formats phones
usually can't, and downloads torrents in the background. It also lets you watch a video while
it's still downloading.

**[Download the latest APK](../../releases/latest)** · Android 7.0 or later ·
[Case study](https://softpixel.in/work/frameflow/)

---

## Screenshots

<table>
  <tr>
    <td align="center"><img src="screenshots/library.png" width="240" alt="Library with Continue Watching and watch stats"><br><b>Library</b></td>
    <td align="center"><img src="screenshots/torrent-detail.png" width="240" alt="Finished torrent with a piece map and its files"><br><b>Torrents</b></td>
    <td align="center"><img src="screenshots/settings.png" width="240" alt="Settings with accent colours and app icons"><br><b>Settings</b></td>
  </tr>
</table>

<img src="screenshots/player.png" alt="The player in landscape with seek, audio and picture-in-picture controls">

---

## Features

**Plays what other players won't**
- Built directly on AndroidX Media3 (ExoPlayer), with hardware decoding first and software as a
  fallback.
- Decodes DTS, TrueHD and AC3 audio with FFmpeg, so movie MKVs play with sound on phones that
  lack those decoders.
- Embedded and external subtitles (SRT, ASS/SSA, PGS), multiple audio tracks, and playback speed.
- Damaged files keep playing: FrameFlow skips past corrupt sections instead of stopping.

**Seeking that feels instant**
- Scrubbing shows real frames as you drag, and seeks jump to the nearest keyframe while you scrub.
- Precise seeking lands on the exact frame; turn it off for fast seeks in files with sparse
  keyframes.
- Files that can't be seeked, and servers that don't support it, are detected and explained
  rather than leaving you waiting.

**Cinema audio for headphones**
- Places 5.1 and 7.1 channels around you as virtual speakers, with a light room effect, while
  keeping dialogue clear and centred.
- Turns itself off on the phone speaker and back on when headphones connect.

**Torrents**
- Paste a magnet link or open a `.torrent` file, or tap one in any other app.
- Downloads continue in the background, survive restarts, and notify you when they finish.
- Watch videos while they download: the parts you're watching are fetched first.
- Pick which files to download, set speed and seeding limits, and see peers, trackers and a live
  piece map.

**Everything else**
- Continue Watching, resume points and watch-time stats.
- Picture-in-picture, gesture controls, auto-rotate and a lock button.
- Streams from your own servers (Jellyfin, a NAS or any direct link), with custom headers.
- Six accent colours with matching app icons.
- No account, no ads, no tracking.

FrameFlow doesn't host, index or link to any content. Use it for your own files and for
downloads you have the right to make, such as public-domain and Creative Commons films.

---

## Install

Open the [latest release](../../releases/latest) on your phone and download the APK for your
device:

- `arm64-v8a`: almost every phone from the last several years
- `armeabi-v7a`: older 32-bit phones
- `x86_64`: emulators and Chromebooks

Android asks you to allow installs from your browser the first time. After that, FrameFlow
checks this repository for new versions and updates itself (Settings → Updates).

---

Made by [softpixel](https://softpixel.in), an app and web studio in Hyderabad.
Read how FrameFlow was built in the [case study](https://softpixel.in/work/frameflow/).

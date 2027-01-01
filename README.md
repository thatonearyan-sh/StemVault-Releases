<p align="center">
  <img src="images/cover.jpg" width="100%" alt="Stem Vault for macOS — Isolate a part. Loop a line. Play along.">
</p>

<p align="center">
  <strong>Stem Vault is a music player for learning songs by ear.</strong><br>
  Hear the bass on its own, sing over the instrumental or slow down a tricky phrase.
</p>

<p align="center">
  <a href="https://github.com/thatonearyan-sh/StemVault-Releases/releases/latest/download/StemVault-arm64.dmg"><img src="images/download.png" height="49" alt="Download Stem Vault for Mac (Apple silicon DMG)"></a>
  &nbsp;
  <a href="https://stemv.in"><img src="images/web.png" height="49" alt="Open the web player"></a>
</p>

<p align="center">
  <strong>Apple silicon</strong> &nbsp; · &nbsp; macOS 13 or later &nbsp; · &nbsp; <a href="https://github.com/thatonearyan-sh/StemVault-Releases/releases/tag/v1.0.5">v1.0.5</a> &nbsp; · &nbsp; 183 MB
</p>

<p align="center">
  <a href="#install">Install</a> &nbsp; / &nbsp;
  <a href="#practice">Practice</a> &nbsp; / &nbsp;
  <a href="#dynamic-island">Dynamic Island</a> &nbsp; / &nbsp;
  <a href="#offline-listening">Offline listening</a> &nbsp; / &nbsp;
  <a href="#shortcuts">Shortcuts</a>
</p>

![Stem Vault playing Window Seat with the playlist on the left, word-by-word lyrics in the middle and six independent mixer channels on the right](images/player.jpg)

## Install

**[New in 1.0.5](notes/v1.0.5.md)** · Expand the Dynamic Island to mix instruments, follow timed lyrics and see what plays next. Press **Shift + F** in the player for fullscreen listening.

1. [Download the disk image](https://github.com/thatonearyan-sh/StemVault-Releases/releases/latest/download/StemVault-arm64.dmg) and open **StemVault-arm64.dmg**.
2. Drag **Stem Vault** into **Applications**. If you’re updating, quit the old app first and choose **Replace**.
3. Eject the disk image and open **Stem Vault** from Applications.

> [!IMPORTANT]
> Version 1.0.5 is ad hoc signed and hasn’t been notarized by Apple. macOS may block the first launch. Only open a download you trust.

<details>
<summary><strong>Verify the download or check for updates</strong></summary>

Download [SHA256SUMS](https://github.com/thatonearyan-sh/StemVault-Releases/releases/latest/download/SHA256SUMS) from the same release as the DMG. With both files in Downloads, open Terminal and run

```sh
cd ~/Downloads && shasum -a 256 -c SHA256SUMS
```

Look for **StemVault-arm64.dmg: OK**. If the check fails, discard the file and download both assets again from the [release page](https://github.com/thatonearyan-sh/StemVault-Releases/releases/latest).

Updates are manual. To get a notification when a new build ships, choose **Watch → Custom → Releases** on this repository.

</details>

## Practice

**Start with the part you want to hear.** Pick a song marked **STEM ✓**. In the mixer, press **S** beside Guitar to hear it alone. Switch to **M** to take the guitar out and play the part yourself. Double-click a slider to return it to 100%, or use **Reset Mix** to bring the whole band back.

**Stay with one phrase.** Press <kbd>⌘</kbd> + <kbd>F</kbd> to find a lyric, then click a word to jump there. Hold <kbd>Shift</kbd> and drag across the waveform to loop a passage. Drag either marker to fine-tune the start or end.

![Practice view with a highlighted lyric, an A–B loop from 0:39 to 1:00 and shortcuts to song sections](images/practice.jpg)

<details>
<summary><strong>Explore the home screen and library</strong></summary>

![The illustrated Stem Vault home screen](images/home.jpg)

Search by song, artist or a lyric you remember. Choose **Downloaded** to see what you can play offline.

![Library with illustrated record sleeves and filters for favourites, videos and downloads](images/shelves.jpg)

</details>

## Dynamic Island

Keep your music in reach while you work. Hover over the top of the screen to see the current lyric and the next track. Scrub, repeat, favourite a song or change the volume without switching windows.

<p align="center">
  <img src="images/island.png" width="390" alt="Dynamic Island showing the active lyric in Window Seat, Radio Gold up next, playback controls and a volume slider">
</p>

<details>
<summary><strong>Watch the words follow playback · 7 seconds · silent</strong></summary>

<p align="center">
  <img src="images/now-playing.webp" width="390" alt="Silent screen recording of the Island highlighting each word as playback advances">
</p>

</details>

Prefer a single icon? Open **Settings → General → Menu bar** and select **Menu Bar Icon**. You can also keep the Island and hide its lyrics.

## Offline listening

Open a song’s **Downloads** tab or choose **Download playlist**. Pick the smallest option that covers what you’ll use.

| Choose | What’s saved | Best for |
| --- | --- | --- |
| **Lite** | Full mix, available lyrics, waveform and sections | Listening and line practice |
| **+ Video** | Everything in Lite plus the preview video where available | Watching offline |
| **Full Vault** | Everything in + Video plus all six stems | Mixing and soloing offline |

Full Vault skips songs whose stems are still pending. You can upgrade a saved song in place.

<details>
<summary><strong>See the download picker and find your files</strong></summary>

<p align="center">
  <img src="images/tiers.png" width="445" alt="Playlist download picker with Lite, + Video and Full Vault options">
</p>

Permanent saves live in **Finder → Downloads → Stem Vault**. Check **Settings → Storage** for the space used by downloads, playback cache and browser cache. Temporary playback files expire after two hours of inactivity.

If a transfer stops, check the song’s Downloads tab before going offline. An interrupted song may need to be downloaded again.

</details>

## Shortcuts

| Find and play | Action | Practice | Action |
| --- | --- | --- | --- |
| <kbd>⌘ K</kbd> | Find a song | <kbd>⌘ F</kbd> | Find a lyric |
| <kbd>Space</kbd> | Play or pause | <kbd>A</kbd> / <kbd>B</kbd> | Set loop points |
| <kbd>←</kbd> / <kbd>→</kbd> | Seek five seconds | <kbd>L</kbd> | Toggle the loop |
| <kbd>↑</kbd> / <kbd>↓</kbd> | Adjust volume | <kbd>R</kbd> | Repeat the line |
| <kbd>M</kbd> | Mute or unmute | <kbd>,</kbd> / <kbd>.</kbd> | Previous or next line |
| <kbd>Q</kbd> | Open the queue | <kbd>?</kbd> | Show shortcuts |
| <kbd>Shift F</kbd> | Toggle fullscreen listening | | |

---

<p align="center">
  <strong><a href="https://github.com/thatonearyan-sh/StemVault-Releases/releases/latest">Latest release</a> &nbsp; · &nbsp; <a href="notes/v1.0.5.md">What changed in 1.0.5</a> &nbsp; · &nbsp; <a href="https://github.com/thatonearyan-sh/StemVault-Releases/issues/new">Report a problem</a> &nbsp; · &nbsp; <a href="https://stemv.in">stemv.in</a></strong>
</p>

<sub>Captured in Stem Vault 1.0.4 with a fictional music library. This repository hosts Mac releases, release notes and public catalog configuration. The application source is private.</sub>

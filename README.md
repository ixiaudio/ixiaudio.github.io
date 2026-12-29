# ixi audio

Source of [www.ixi-audio.net](https://www.ixi-audio.net/), the website of **ixi audio**, an experimental project started in 2001 that creates digital musical instruments and environments for generative music.

ixi software explores the computer as a workshop for building non-conventional musical tools: instead of imitating acoustic instruments or studio equipment, it uses graphical, screen-based interfaces to play with sound and musical patterns. The software is free to download.

## What you will find on the site

- **Software**: the ixi instruments (Slicer, Lauki, SpinDrum, StockSynth, GrainBox, Connector, Picker and others), with their documentation and downloads.
- **[ixi lang](https://www.ixi-audio.net/ixilang/ixi-lang-web.html)**: a live coding environment, originally built on SuperCollider, with an experimental version that runs in the browser.
- **[ixiQuarks](https://www.ixi-audio.net/ixiquarks/)**: an improvisation environment built as an extension of SuperCollider.
- **[Classic web ports](https://www.ixi-audio.net/classic-web-port/)**: browser reconstructions of the original ixi applications, for archival and research use.
- **Backyard**: code, tutorials and texts on SuperCollider, Pure Data, Python, Processing and Open Sound Control (OSC).
- **Label**: releases from the ixi netlabel.
- **Research and other projects**: the [digital txalaparta](https://www.ixi-audio.net/txalaparta/), the [survey on musical instruments](https://www.ixi-audio.net/survey/) and the [Basque-Icelandic pidgin](https://www.ixi-audio.net/pidgin/) sound project.
- **News and archive**: activity since 2001.

Much of this is historical material, preserved for archival and research purposes. Some external links and downloads may no longer be available, and some older applications need systems or plug-ins that are now obsolete.

## Repository structure

| Path | Contents |
| --- | --- |
| `index.html` | Entry page (original-style HTML/CSS layout without frames) |
| `content/` | Main pages, images, downloads and news archive |
| `classic-web-port/` | Browser versions of the original applications |
| `ixilang/`, `ixiquarks/` | ixi lang and ixiQuarks |
| `txalaparta/`, `survey/`, `pidgin/` | Research and other projects |
| `cgi-bin/` | Perl scripts from the former server, kept as an archive (GitHub Pages does not run them) |
| `CNAME` | Custom domain for GitHub Pages |

## Branch status

`master` is the production and active development branch. The main website now uses HTML and CSS without frames. The original framed site as of 29 December 2026 is preserved in [`archive-frames-2026-12-29`](https://github.com/ixiaudio/ixiaudio.github.io/tree/archive-frames-2026-12-29). The former `modern-original-2026` preview branch is no longer maintained separately.

## Running it locally

It is a static site with no build step. From the root of the repository:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

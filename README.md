<h1 align="center">Yt Dlp GUI Plugins - Plugin-Driven Video Downloader on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-3fb950?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-6f42c1?style=flat" alt="Version v1.0"></p>
​
<p align="center"><i>Yt Dlp GUI Plugins, yt-dlp graphical interface, plugin-based downloads, Windows video downloader, extensible download manager</i></p>

<p align="center"><img src="./assets/cover.png" alt="Yt Dlp GUI Plugins on Windows, reference page banner" width="100%"></p>

<h2 align="center">✅ Grab the Installer</h2>

<p align="center">
  <a href="https://craftappstar2004.github.io/yt-dlp-gui-plugins/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A media archivist at a small regional library service, three years into using Yt Dlp GUI Plugins to pull public-record video and audio from institutional channels, then sort and label the results before they go into the catalogue.

## Opening question

> Q: What does a normal day look like in Yt Dlp GUI Plugins?

Most mornings I open the app, paste a batch of channel URLs from the queue I built the night before, and let the plugin pipeline handle the naming and folder rules. The plugin panel on the right is where I actually live: I toggle the metadata plugin on, the filename sanitiser off for one source, and hit Start. That is the whole job.

## On the workflow

> Q: How do you start a project in Yt Dlp GUI Plugins?

I create a preset first, not a download. The preset holds my output template, the plugin chain, and the post-processing order. I keep four presets, one per source type. Starting with a preset means the Batch Queue runs identically every time, and I never hand-edit the yt-dlp arguments in the advanced box.

> Q: What does the middle of a session look like?

Watching the log pane, mostly. When a plugin chain misbehaves, the log tells me which hook fired and what it returned, and I disable that plugin in the Plugin Manager instead of killing the job. If a source starts throttling, I drop the concurrency slider in the Queue settings and let the remaining items drain.

> Q: How do you finish and deliver the batch?

I run the post-process pass from the Completed tab: thumbnails embedded, sidecar JSON written, then the Archive Export writes a manifest CSV of everything pulled that day. That manifest goes to the cataloguer, and the files land in the dated folder the output template built.

## Hot takes
​
| Topic | Hot take |
| --- | --- |
| Presets | worth building before your first download |
| Plugin order | matters more than which plugins you pick |
| Concurrency | best kept at defaults |
| Log pane | underrated by almost everyone |
| Archive Export | the reason to use a GUI at all |

## Closing question

> Q: What would you tell someone starting with Yt Dlp GUI Plugins today?

Turn on the log pane on day one and leave it on. You will learn how the plugin chain actually runs in an afternoon instead of guessing for a month. After that, build one preset and reuse it until it is boring.

## Notes

Yt Dlp GUI Plugins is a third-party graphical front end for yt-dlp. yt-dlp and YouTube are the property of their respective owners, and this project is not affiliated with or endorsed by either. Plugin behaviour depends on the individual plugin's author.

<!-- m:228e95b666 -->


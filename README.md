<a id="top"></a>

<p align="right">
  <a href="#user-content-releases"><img align="left" src="assets/generated/latest.svg" width="252" alt="Latest stable release · browse downloads"></a>
  <a href="#user-content-top" title="English"><img src="assets/ui/btn-language-en-active.svg" width="96" height="32" alt="English — current language"></a>&nbsp;<a href="README.ko.md" title="한국어로 읽기"><img src="assets/ui/btn-language-ko.svg" width="96" height="32" alt="한국어"></a>
</p>

<div align="center">

<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 640px)" srcset="assets/hero-compact.svg#still">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/hero.svg#still">
  <source media="(max-width: 640px)" srcset="assets/hero-compact.svg">
  <img src="assets/hero.svg" width="100%" alt="DEUXDOOM — Software engineering. Desktop applications, automation and developer utilities.">
</picture>

<picture>
  <source media="(max-width: 640px)" srcset="assets/summary-compact.svg">
  <img src="assets/summary.svg" width="100%" alt="Windows desktop software · First release in February 2013 · Python, C# and C++">
</picture>

<p>
  <a href="#user-content-software"><b>Software</b></a>&nbsp;·&nbsp;<a href="#user-content-toolbox"><b>Toolbox</b></a>&nbsp;·&nbsp;<a href="#user-content-insights"><b>Activity</b></a> &emsp;
  <a href="#user-content-releases"><b>Releases</b></a>&nbsp;·&nbsp;<a href="#user-content-engineering"><b>Engineering</b></a>&nbsp;·&nbsp;<a href="#user-content-connect"><b>Connect</b></a>
</p>

</div>

<a id="about"></a>

I design, build and maintain Windows apps independently. I use Python and C# for desktop interfaces and C++ for timing-sensitive work like measuring controller input and processing video frames.

<a id="software"></a>

## Featured Software

<details>
<summary><b>Find an app by task</b></summary>

- [01 · TVer Downloader](#user-content-tver-downloader) — TVer episodes
- [02 · ChzzkDownloader](#user-content-chzzk-downloader) — CHZZK recordings
- [03 · PICVIUM](#user-content-picvium) — Photo editing
- [04 · FrameDoubler](#user-content-frame-doubler) — Frame generation
- [05 · GamePadTester](#user-content-gamepad-tester) — Controller tests
- [06 · SteamSlice](#user-content-steam-slice) — Steam showcases
- [07 · ShadowPlay Notifier](#user-content-shadowplay-notifier) — Recording status
- [08 · AI Agents Usage Monitor](#user-content-ai-agents-usage-monitor) — Usage limits

</details>

<a id="tver-downloader"></a>

### 01 · TVer Downloader

**A download queue for TVer series and individual episodes**

<a href="https://github.com/deuxdoom/TVerDownloader"><img align="right" width="396" src="assets/projects/01-tver-downloader.png" alt="TVer Downloader in light mode with episode thumbnails and progress bars"></a>

Paste a TVer series link to see air dates, days left to watch and which episodes you already have. The app remembers episodes you skip when it checks your favorites.

- Restore interrupted jobs and choose when the queue resumes.
- Embed Japanese subtitles or save them as separate files.

<b>Stack</b>&nbsp; `Python` `PyQt6` `yt-dlp` `FFmpeg` `NVENC`<br>
<b>Distribution</b>&nbsp; [Freeware (personal, non-commercial use)](https://github.com/deuxdoom/TVerDownloader#license) · source&nbsp;not&nbsp;published · Windows&nbsp;10/11&nbsp;x64<br>
<b>Latest</b>&nbsp; <a href="https://github.com/deuxdoom/TVerDownloader/releases/latest"><img align="absmiddle" src="assets/generated/release-tver-downloader.svg" alt="Latest stable release of TVer Downloader"></a>

<a href="https://github.com/deuxdoom/TVerDownloader"><img width="88" src="assets/ui/btn-repository.svg" alt="Repository"></a> <a href="https://github.com/deuxdoom/TVerDownloader/releases/latest"><img width="88" src="assets/ui/btn-download.svg" alt="Download"></a> <a href="https://deuxdoom.github.io/TVerDownloader/"><img width="88" src="assets/ui/btn-website.svg" alt="Website"></a>

<br clear="right">

<a id="chzzk-downloader"></a>

### 02 · ChzzkDownloader

**CHZZK live recording, video downloads and chat archives**

<a href="https://github.com/deuxdoom/ChzzkDownloader"><img align="right" width="396" src="assets/projects/02-chzzk-downloader.png" alt="ChzzkDownloader showing the download queue, progress and completed videos"></a>

Browse a favorite channel or paste a link from CHZZK, YouTube, Instagram or TVer. Pick a time range for a clip or save the audio as MP3.

- Stop a live recording and keep everything captured so far.
- Save CHZZK replay chat on its own or alongside the video.

<b>Stack</b>&nbsp; `Python` `PySide6` `yt-dlp` `FFmpeg` `NVENC`<br>
<b>Distribution</b>&nbsp; [Freeware (personal, non-commercial use)](https://github.com/deuxdoom/ChzzkDownloader#license) · source&nbsp;not&nbsp;published · Windows&nbsp;10/11&nbsp;x64<br>
<b>Latest</b>&nbsp; <a href="https://github.com/deuxdoom/ChzzkDownloader/releases/latest"><img align="absmiddle" src="assets/generated/release-chzzk-downloader.svg" alt="Latest stable release of ChzzkDownloader"></a>

<a href="https://github.com/deuxdoom/ChzzkDownloader"><img width="88" src="assets/ui/btn-repository.svg" alt="Repository"></a> <a href="https://github.com/deuxdoom/ChzzkDownloader/releases/latest"><img width="88" src="assets/ui/btn-download.svg" alt="Download"></a> <a href="https://deuxdoom.github.io/ChzzkDownloader/"><img width="88" src="assets/ui/btn-website.svg" alt="Website"></a>

<br clear="right">

<a id="picvium"></a>

### 03 · PICVIUM

**A photo viewer and editor for RAW files, graphics and documents**

<a href="https://github.com/deuxdoom/PICVIUM"><img align="right" width="396" src="assets/projects/03-picvium.png" alt="PICVIUM showing a photograph and its EXIF camera settings"></a>

Compare up to four photos side by side with synchronized views. Check EXIF data and the RGB histogram, then reuse the same edits across a folder.

- Adjust curves, add watermarks and batch-convert to formats including AVIF and JPEG XL.
- Run Real-ESRGAN locally on a Vulkan GPU and compare the result before saving.

<b>Stack</b>&nbsp; `C#` `.NET 10` `Avalonia 12` `Magick.NET` `LibRaw` `PDFium` `Real-ESRGAN / Vulkan`<br>
<b>Distribution</b>&nbsp; [Freeware (personal, non-commercial use)](https://github.com/deuxdoom/PICVIUM#license) · source&nbsp;not&nbsp;published · Windows&nbsp;10/11&nbsp;x64<br>
<b>Latest</b>&nbsp; <a href="https://github.com/deuxdoom/PICVIUM/releases/latest"><img align="absmiddle" src="assets/generated/release-picvium.svg" alt="Latest stable release of PICVIUM"></a>

<a href="https://github.com/deuxdoom/PICVIUM"><img width="88" src="assets/ui/btn-repository.svg" alt="Repository"></a> <a href="https://github.com/deuxdoom/PICVIUM/releases/latest"><img width="88" src="assets/ui/btn-download.svg" alt="Download"></a> <a href="https://deuxdoom.github.io/PICVIUM/"><img width="88" src="assets/ui/btn-website.svg" alt="Website"></a>

<br clear="right">

<a id="frame-doubler"></a>

### 04 · FrameDoubler

**Real-time frame generation for console capture and recordings**

<a href="https://github.com/deuxdoom/FrameDoubler"><img align="right" width="396" src="assets/projects/04-frame-doubler.png" alt="FrameDoubler Pro mode showing the capture preview, NVIDIA VFG settings and frame statistics"></a>

A console can send the same frame twice over a 60 Hz connection. FrameDoubler filters repeated frames and uses NVIDIA VFG or DLSS to generate the motion in between on supported GeForce RTX GPUs.

- Preview and record a capture card feed, or convert a 30 fps recording to 60 fps without a card.
- Built on [Veyra](https://github.com/Likely7/Veyra-NRVideo) and [PushFPS](https://github.com/DosukaSOL/PushFPS). [See the frame sequence](#user-content-engineering).

<b>Stack</b>&nbsp; `C++20` `Qt 6 / QML` `FFmpeg` `NVIDIA VFG` `DLSS`<br>
<b>Distribution</b>&nbsp; [Open source (GPL-3.0)](https://github.com/deuxdoom/FrameDoubler#license) · source&nbsp;published · Windows&nbsp;10/11&nbsp;x64<br>
<b>Latest</b>&nbsp; <a href="https://github.com/deuxdoom/FrameDoubler/releases/latest"><img align="absmiddle" src="assets/generated/release-frame-doubler.svg" alt="Latest stable release of FrameDoubler"></a>

<a href="https://github.com/deuxdoom/FrameDoubler"><img width="88" src="assets/ui/btn-repository.svg" alt="Repository"></a> <a href="https://github.com/deuxdoom/FrameDoubler/releases/latest"><img width="88" src="assets/ui/btn-download.svg" alt="Download"></a> <a href="https://deuxdoom.github.io/FrameDoubler/"><img width="88" src="assets/ui/btn-website.svg" alt="Website"></a>

<br clear="right">

<a id="gamepad-tester"></a>

### 05 · GamePadTester

**Controller diagnostics for sticks, triggers and polling rate**

<a href="https://github.com/deuxdoom/GamePadTester"><img align="right" width="396" src="assets/projects/05-gamepad-tester.png" alt="GamePadTester showing the controller layout, stick plots and trigger levels"></a>

Check stick drift, circularity and snapback using raw input. A dedicated C++ thread measures the time between reports independently of the display refresh rate.

- Compare measurements with Gamepadla data and export a results card.
- Test buttons, vibration, motion sensors and touchpads on supported devices.

<b>Stack</b>&nbsp; `Python` `PySide6` `C++20` `SDL3` `XInput` `HID`<br>
<b>Distribution</b>&nbsp; [Freeware (personal and business use)](https://github.com/deuxdoom/GamePadTester#license) · source&nbsp;not&nbsp;published · Windows&nbsp;10/11<br>
<b>Latest</b>&nbsp; <a href="https://github.com/deuxdoom/GamePadTester/releases/latest"><img align="absmiddle" src="assets/generated/release-gamepad-tester.svg" alt="Latest stable release of GamePadTester"></a>

<a href="https://github.com/deuxdoom/GamePadTester"><img width="88" src="assets/ui/btn-repository.svg" alt="Repository"></a> <a href="https://github.com/deuxdoom/GamePadTester/releases/latest"><img width="88" src="assets/ui/btn-download.svg" alt="Download"></a> <a href="https://deuxdoom.github.io/GamePadTester/"><img width="88" src="assets/ui/btn-website.svg" alt="Website"></a>

<br clear="right">

<a id="steam-slice"></a>

### 06 · SteamSlice

**Five animated panels for a Steam Workshop showcase**

<a href="https://github.com/deuxdoom/SteamSlice"><img align="right" width="396" src="assets/projects/06-steam-slice.png" alt="SteamSlice previewing five numbered panels with their file sizes"></a>

Select a segment of a video or open a GIF. SteamSlice accounts for the four-pixel gaps between panels so the scene lines up across a Steam profile.

- Preview five 188 px slices and check the file size of each one.
- Compress each GIF locally, reducing colors before dropping frames to meet the upload limit.

<b>Stack</b>&nbsp; `Python` `PyQt6` `Gifsicle` `FFmpeg` `PyInstaller`<br>
<b>Distribution</b>&nbsp; [Open source (GPL-3.0)](https://github.com/deuxdoom/SteamSlice#license) · source&nbsp;published · Windows&nbsp;10/11&nbsp;x64<br>
<b>Latest</b>&nbsp; <a href="https://github.com/deuxdoom/SteamSlice/releases/latest"><img align="absmiddle" src="assets/generated/release-steam-slice.svg" alt="Latest stable release of SteamSlice"></a>

<a href="https://github.com/deuxdoom/SteamSlice"><img width="88" src="assets/ui/btn-repository.svg" alt="Repository"></a> <a href="https://github.com/deuxdoom/SteamSlice/releases/latest"><img width="88" src="assets/ui/btn-download.svg" alt="Download"></a> <a href="https://deuxdoom.github.io/SteamSlice/"><img width="88" src="assets/ui/btn-website.svg" alt="Website"></a>

<br clear="right">

<a id="shadowplay-notifier"></a>

### 07 · ShadowPlay Notifier

**Recording status on a second monitor**

<a href="https://github.com/deuxdoom/Shadowplay-Notifier"><img align="right" width="396" src="assets/projects/07-shadowplay-notifier.png" alt="ShadowPlay Notifier in idle mode with a clock, weather and the current track"></a>

See elapsed time, file size and remaining disk space while recording with ShadowPlay, AVerMedia Streaming Center or Veyra.

- Detect recordings by checking file growth and write access without changing the video files.
- Show a clock, weather and the current track between recordings.

<b>Stack</b>&nbsp; `Python` `Tkinter` `PyInstaller` `Open-Meteo`<br>
<b>Distribution</b>&nbsp; [Open source (MIT)](https://github.com/deuxdoom/Shadowplay-Notifier#license) · source&nbsp;published · Windows&nbsp;10+<br>
<b>Latest</b>&nbsp; <a href="https://github.com/deuxdoom/Shadowplay-Notifier/releases/latest"><img align="absmiddle" src="assets/generated/release-shadowplay-notifier.svg" alt="Latest stable release of ShadowPlay Notifier"></a>

<a href="https://github.com/deuxdoom/Shadowplay-Notifier"><img width="88" src="assets/ui/btn-repository.svg" alt="Repository"></a> <a href="https://github.com/deuxdoom/Shadowplay-Notifier/releases/latest"><img width="88" src="assets/ui/btn-download.svg" alt="Download"></a> <a href="https://deuxdoom.github.io/Shadowplay-Notifier/"><img width="88" src="assets/ui/btn-website.svg" alt="Website"></a>

<br clear="right">

<a id="ai-agents-usage-monitor"></a>

### 08 · AI Agents Usage Monitor

**Claude and Codex usage limits in the Windows tray**

<a href="https://github.com/deuxdoom/usage-monitor-for-claude"><img align="right" width="396" src="assets/projects/08-ai-agents-usage-monitor.png" alt="AI Agents Usage Monitor with the detailed popup and single-line usage bar"></a>

I extended [Jens Duttke’s usage-monitor-for-claude](https://github.com/jens-duttke/usage-monitor-for-claude) with Codex support, a one-line view next to the clock and a verified in-app updater.

- Check session and weekly limits, reset times and remaining credits.
- Compare account limits with per-model token counts from local session logs.

<b>Stack</b>&nbsp; `Python` `pywebview` `pystray` `PyInstaller` `C#`<br>
<b>Distribution</b>&nbsp; [Open source (MIT)](https://github.com/deuxdoom/usage-monitor-for-claude#license) · source&nbsp;published · Windows&nbsp;10/11&nbsp;x64<br>
<b>Latest</b>&nbsp; <a href="https://github.com/deuxdoom/usage-monitor-for-claude/releases/latest"><img align="absmiddle" src="assets/generated/release-ai-agents-usage-monitor.svg" alt="Latest stable release of AI Agents Usage Monitor"></a>

<a href="https://github.com/deuxdoom/usage-monitor-for-claude"><img width="88" src="assets/ui/btn-repository.svg" alt="Repository"></a> <a href="https://github.com/deuxdoom/usage-monitor-for-claude/releases/latest"><img width="88" src="assets/ui/btn-download.svg" alt="Download"></a> <a href="https://deuxdoom.github.io/usage-monitor-for-claude/"><img width="88" src="assets/ui/btn-website.svg" alt="Website"></a>

<br clear="right">

<sub>All trademarks belong to their respective owners. These independent projects have no affiliation with or endorsement from the companies named above.</sub>

<a id="toolbox"></a>

## Engineering Toolbox

| Area | Tools in use |
|:---|:---|
| **Desktop&nbsp;UI** | Python · PyQt6 [01](#user-content-tver-downloader) [06](#user-content-steam-slice) · PySide6 [02](#user-content-chzzk-downloader) [05](#user-content-gamepad-tester) · Tkinter [07](#user-content-shadowplay-notifier) · pywebview [08](#user-content-ai-agents-usage-monitor) |
| **Native&nbsp;code** | C++20 · Qt 6 / QML [04](#user-content-frame-doubler) · SDL3 / XInput / HID [05](#user-content-gamepad-tester) |
| **Imaging** | C# · .NET 10 · Avalonia · Magick.NET · LibRaw · PDFium · Vulkan [03](#user-content-picvium) |
| **Video** | FFmpeg [01](#user-content-tver-downloader) [02](#user-content-chzzk-downloader) [04](#user-content-frame-doubler) [06](#user-content-steam-slice) · NVENC [01](#user-content-tver-downloader) [02](#user-content-chzzk-downloader) · NVIDIA VFG / DLSS [04](#user-content-frame-doubler) |
| **Automation** | [SteamSlice CLI](#user-content-steam-slice) · [Usage alerts and event commands](#user-content-ai-agents-usage-monitor) · [Profile refresh](.github/workflows/refresh-data.yml) |

<a id="insights"></a>

## Release Activity

The chart covers the eight featured apps. Downloads count GitHub release files, including repeat downloads.

<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 640px)" srcset="assets/generated/insights-compact.svg#still">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/generated/insights.svg#still">
  <source media="(max-width: 640px)" srcset="assets/generated/insights-compact.svg">
  <img src="assets/generated/insights.svg" width="100%" alt="Total releases, release file downloads by app and monthly release counts over the past 12 months">
</picture>

<a id="releases"></a>

## Latest Releases

My public releases, newest first. Numbers identify featured apps. The only fork included is [08 · AI Agents Usage Monitor](#user-content-ai-agents-usage-monitor).

<!-- releases:start -->

<a href="https://github.com/deuxdoom/MDViewer/releases/latest"><img src="assets/generated/releases/mdviewer.svg" width="276" alt="MDViewer: latest release v0.0.1, 2026-12-21 (UTC)"></a>
<a href="https://github.com/deuxdoom/ShellTidy/releases/latest"><img src="assets/generated/releases/shell-tidy.svg" width="276" alt="ShellTidy: latest release v0.0.4, 2026-12-21 (UTC)"></a>
<a href="https://github.com/deuxdoom/FrameDoubler/releases/latest"><img src="assets/generated/releases/frame-doubler.svg" width="276" alt="FrameDoubler: latest release v3.2.11, 2026-12-19 (UTC)"></a>
<a href="https://github.com/deuxdoom/ResetCast/releases/latest"><img src="assets/generated/releases/reset-cast.svg" width="276" alt="ResetCast: latest release v1.0.1, 2026-12-15 (UTC)"></a>
<a href="https://github.com/deuxdoom/ImageUpscaler/releases/latest"><img src="assets/generated/releases/image-upscaler.svg" width="276" alt="ImageUpscaler: latest release v1.0.2, 2026-12-13 (UTC)"></a>
<a href="https://github.com/deuxdoom/PICVIUM/releases/latest"><img src="assets/generated/releases/picvium.svg" width="276" alt="PICVIUM: latest release v1.0.7, 2026-12-13 (UTC)"></a>
<a href="https://github.com/deuxdoom/SteamSlice/releases/latest"><img src="assets/generated/releases/steam-slice.svg" width="276" alt="SteamSlice: latest release v1.1.0, 2026-12-13 (UTC)"></a>
<a href="https://github.com/deuxdoom/GamePadTester/releases/latest"><img src="assets/generated/releases/gamepad-tester.svg" width="276" alt="GamePadTester: latest release v3.2.3, 2026-12-12 (UTC)"></a>
<a href="https://github.com/deuxdoom/usage-monitor-for-claude/releases/latest"><img src="assets/generated/releases/ai-agents-usage-monitor.svg" width="276" alt="AI Agents Usage Monitor: latest release v3.9.1, 2026-12-11 (UTC)"></a>
<a href="https://github.com/deuxdoom/TVerDownloader/releases/latest"><img src="assets/generated/releases/tver-downloader.svg" width="276" alt="TVer Downloader: latest release v4.5.5, 2026-12-08 (UTC)"></a>
<a href="https://github.com/deuxdoom/Shadowplay-Notifier/releases/latest"><img src="assets/generated/releases/shadowplay-notifier.svg" width="276" alt="ShadowPlay Notifier: latest release v2.7.5, 2026-12-07 (UTC)"></a>
<a href="https://github.com/deuxdoom/ChzzkDownloader/releases/latest"><img src="assets/generated/releases/chzzk-downloader.svg" width="276" alt="ChzzkDownloader: latest release v1.0.11, 2026-12-04 (UTC)"></a>
<a href="https://github.com/deuxdoom/PARANORMASIGHT-KR-Patch/releases/latest"><img src="assets/generated/releases/paranormasight-kr-patch.svg" width="276" alt="PARANORMASIGHT-KR-Patch: latest release file23-v1.0.1, 2026-11-29 (UTC)"></a>
<a href="https://github.com/deuxdoom/APEXGIFMAKER/releases/latest"><img src="assets/generated/releases/apexgifmaker.svg" width="276" alt="APEX GIF MAKER: latest release v3.2.0, 2026-11-18 (UTC)"></a>
<a href="https://github.com/deuxdoom/VideoBatchConverter/releases/latest"><img src="assets/generated/releases/video-batch-converter.svg" width="276" alt="VideoBatchConverter: latest release v3.0.0, 2026-11-17 (UTC)"></a>

<!-- releases:end -->

<sub>Dates are in UTC. Cards link to stable releases where available. A newer preview is marked “pre”. <a href=".github/workflows/refresh-data.yml">GitHub Actions checks every six hours.</a></sub>

<a id="engineering"></a>

## Engineering in Practice

### Why a 60 Hz feed can still look like 30 fps

A 30 fps game can send each frame twice. In [FrameDoubler](https://github.com/deuxdoom/FrameDoubler#how-it-works), removing the duplicates lets the frame generator estimate a position between two distinct frames. Follow the dot across the two rows.

<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 640px)" srcset="assets/engineering-compact.svg#still">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/engineering.svg#still">
  <source media="(max-width: 640px)" srcset="assets/engineering-compact.svg">
  <img src="assets/engineering.svg" width="100%" alt="The top row repeats each position twice. The lower row inserts a new position halfway between successive originals.">
</picture>

### Recovering from a failed update

[ShadowPlay Notifier](https://github.com/deuxdoom/Shadowplay-Notifier/blob/main/README.md) checks the new executable’s size and SHA-256 before closing the running app. If replacement or restart fails, it restores the previous executable. Settings and logs survive the swap.

<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 640px)" srcset="assets/update-flow-compact.svg#still">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/update-flow.svg#still">
  <source media="(max-width: 640px)" srcset="assets/update-flow-compact.svg">
  <img src="assets/update-flow.svg" width="100%" alt="Download, verify, replace and restart. Restore the backup if replacement or restart fails.">
</picture>

### Input timing and local image processing

- [GamePadTester](https://github.com/deuxdoom/GamePadTester#polling-rate) timestamps raw HID reports on a dedicated C++ thread so UI rendering stays out of the timing loop.
- [PICVIUM](https://github.com/deuxdoom/PICVIUM/blob/main/README.md) checks for a Vulkan GPU and runs Real-ESRGAN on the local machine. You can compare the result with the original before saving a new file.

<a id="connect"></a>

## Connect

For bugs or feature requests, use Issues when the project has them enabled. Include the app version and your Windows build when reporting a bug.

[All repositories](https://github.com/deuxdoom?tab=repositories) · [Mastodon](https://mastodon.social/@deuxdoom) · [GitHub Sponsors](https://github.com/sponsors/deuxdoom)

<details>
<summary>Project websites</summary>

[TVer Downloader](https://deuxdoom.github.io/TVerDownloader/) · [ChzzkDownloader](https://deuxdoom.github.io/ChzzkDownloader/) · [PICVIUM](https://deuxdoom.github.io/PICVIUM/) · [FrameDoubler](https://deuxdoom.github.io/FrameDoubler/) · [GamePadTester](https://deuxdoom.github.io/GamePadTester/) · [SteamSlice](https://deuxdoom.github.io/SteamSlice/) · [ShadowPlay Notifier](https://deuxdoom.github.io/Shadowplay-Notifier/) · [AI Agents Usage Monitor](https://deuxdoom.github.io/usage-monitor-for-claude/)

</details>

<div align="center">

<img src="assets/footer.svg" width="100%" alt="DEUXDOOM">

<sub><a href="#user-content-top">Back to top ↑</a></sub>

</div>

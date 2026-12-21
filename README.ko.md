<a id="top"></a>

<p align="right">
  <a href="#user-content-releases"><img align="left" src="assets/generated/latest.svg" width="252" alt="최신 정식 릴리스 목록으로 이동"></a>
  <a href="README.md" title="Read in English"><img src="assets/ui/btn-language-en.svg" width="96" height="32" alt="English"></a>&nbsp;<a href="#user-content-top" title="한국어"><img src="assets/ui/btn-language-ko-active.svg" width="96" height="32" alt="한국어 — 현재 언어"></a>
</p>

<div align="center">

<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 640px)" srcset="assets/hero-compact.svg#still">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/hero.svg#still">
  <source media="(max-width: 640px)" srcset="assets/hero-compact.svg">
  <img src="assets/hero.svg" width="100%" alt="DEUXDOOM — 소프트웨어 개발. 데스크톱 애플리케이션, 자동화, 개발자 유틸리티.">
</picture>

<picture>
  <source media="(max-width: 640px)" srcset="assets/summary-ko-compact.svg">
  <img src="assets/summary-ko.svg" width="100%" alt="Windows 데스크톱 소프트웨어 · 첫 배포 2013년 2월 · Python, C#, C++">
</picture>

<p>
  <a href="#user-content-software"><b>대&#8288;표&#8288;작</b></a>&nbsp;·&nbsp;<a href="#user-content-toolbox"><b>기&#8288;술</b></a>&nbsp;·&nbsp;<a href="#user-content-insights"><b>통&#8288;계</b></a> &emsp;
  <a href="#user-content-releases"><b>릴&#8288;리&#8288;스</b></a>&nbsp;·&nbsp;<a href="#user-content-engineering"><b>구&#8288;현&nbsp;사&#8288;례</b></a>&nbsp;·&nbsp;<a href="#user-content-connect"><b>연&#8288;락</b></a>
</p>

</div>

<a id="about"></a>

Windows 앱을 직접 설계하고 개발하며 배포와 유지보수까지 맡고 있습니다. 주로 Python과 C#으로 화면을 만들고, 게임패드 입력 간격 측정이나 영상 프레임 처리처럼 타이밍이 중요한 작업에는 C++을 씁니다.

<a id="software"></a>

## 주요 소프트웨어

<details>
<summary><b>용도별로 앱 찾기</b></summary>

- [01 · TVer Downloader](#user-content-tver-downloader) — TVer 회차
- [02 · ChzzkDownloader](#user-content-chzzk-downloader) — 치지직 녹화
- [03 · PICVIUM](#user-content-picvium) — 사진 편집
- [04 · FrameDoubler](#user-content-frame-doubler) — 프레임 생성
- [05 · GamePadTester](#user-content-gamepad-tester) — 게임패드 테스트
- [06 · SteamSlice](#user-content-steam-slice) — Steam 전시대
- [07 · ShadowPlay Notifier](#user-content-shadowplay-notifier) — 녹화 상태
- [08 · AI Agents Usage Monitor](#user-content-ai-agents-usage-monitor) — 사용 한도

</details>

<a id="tver-downloader"></a>

### 01 · TVer Downloader

**TVer 시리즈에서 원하는 회차만 골라 받는 다운로더**

<a href="https://github.com/deuxdoom/TVerDownloader"><img align="right" width="396" src="assets/projects/01-tver-downloader.png" alt="회차별 미리보기와 진행률을 보여 주는 TVer Downloader의 밝은 테마 화면"></a>

시리즈 주소를 넣으면 방송일, 시청 기한까지 남은 날, 이미 받은 회차를 한눈에 볼 수 있습니다. 선택을 해제한 회차는 다음에 즐겨찾기를 확인할 때도 건너뜁니다.

- 앱을 다시 열면 중단된 작업을 복원하고, 원하는 시점에 대기열을 다시 시작할 수 있습니다.
- 일본어 자막은 영상에 넣거나 별도 파일로 저장할 수 있습니다.

<b>기술</b>&nbsp; `Python` `PyQt6` `yt-dlp` `FFmpeg` `NVENC`<br>
<b>배포</b>&nbsp; [프&#8288;리&#8288;웨&#8288;어 (개&#8288;인·비&#8288;상&#8288;업&#8288;적 사&#8288;용)](https://github.com/deuxdoom/TVerDownloader#license) · 소&#8288;스&nbsp;비&#8288;공&#8288;개 · Windows&nbsp;10/11&nbsp;x64<br>
<b>최신 버전</b>&nbsp; <a href="https://github.com/deuxdoom/TVerDownloader/releases/latest"><img align="absmiddle" src="assets/generated/release-tver-downloader.svg" alt="TVer Downloader 최신 정식 릴리스"></a>

<a href="https://github.com/deuxdoom/TVerDownloader"><img width="88" src="assets/ui/btn-repository.svg" alt="저장소"></a> <a href="https://github.com/deuxdoom/TVerDownloader/releases/latest"><img width="88" src="assets/ui/btn-download.svg" alt="다운로드"></a> <a href="https://deuxdoom.github.io/TVerDownloader/"><img width="88" src="assets/ui/btn-website.svg" alt="웹사이트"></a>

<br clear="right">

<a id="chzzk-downloader"></a>

### 02 · ChzzkDownloader

**치지직 라이브 녹화와 다시보기 영상·채팅 저장**

<a href="https://github.com/deuxdoom/ChzzkDownloader"><img align="right" width="396" src="assets/projects/02-chzzk-downloader.png" alt="다운로드 진행률과 완료된 영상을 보여 주는 ChzzkDownloader 대기열"></a>

즐겨찾는 치지직 채널에서 영상을 고르거나 YouTube, Instagram, TVer 등의 주소를 붙여 넣습니다. 긴 영상에서 필요한 구간만 받거나 소리만 MP3로 저장할 수 있습니다.

- 라이브 녹화를 멈추면 그 시점까지 녹화한 내용을 저장합니다.
- 치지직 다시보기 채팅은 영상과 함께 받거나 채팅만 따로 받을 수 있습니다.

<b>기술</b>&nbsp; `Python` `PySide6` `yt-dlp` `FFmpeg` `NVENC`<br>
<b>배포</b>&nbsp; [프&#8288;리&#8288;웨&#8288;어 (개&#8288;인·비&#8288;상&#8288;업&#8288;적 사&#8288;용)](https://github.com/deuxdoom/ChzzkDownloader#license) · 소&#8288;스&nbsp;비&#8288;공&#8288;개 · Windows&nbsp;10/11&nbsp;x64<br>
<b>최신 버전</b>&nbsp; <a href="https://github.com/deuxdoom/ChzzkDownloader/releases/latest"><img align="absmiddle" src="assets/generated/release-chzzk-downloader.svg" alt="ChzzkDownloader 최신 정식 릴리스"></a>

<a href="https://github.com/deuxdoom/ChzzkDownloader"><img width="88" src="assets/ui/btn-repository.svg" alt="저장소"></a> <a href="https://github.com/deuxdoom/ChzzkDownloader/releases/latest"><img width="88" src="assets/ui/btn-download.svg" alt="다운로드"></a> <a href="https://deuxdoom.github.io/ChzzkDownloader/"><img width="88" src="assets/ui/btn-website.svg" alt="웹사이트"></a>

<br clear="right">

<a id="picvium"></a>

### 03 · PICVIUM

**RAW 사진부터 그래픽과 문서까지 열어 보는 이미지 뷰어·편집기**

<a href="https://github.com/deuxdoom/PICVIUM"><img align="right" width="396" src="assets/projects/03-picvium.png" alt="사진과 EXIF 촬영 정보를 함께 표시한 PICVIUM"></a>

사진을 최대 네 장까지 나란히 놓고 같은 위치를 확대해 비교합니다. EXIF와 RGB 히스토그램을 확인하고, 한 번 정한 편집 설정을 폴더 전체에 적용할 수 있습니다.

- 커브 조정과 워터마크 삽입을 지원하며 AVIF, JPEG XL 등으로 일괄 변환합니다.
- PC의 Vulkan GPU로 Real-ESRGAN을 실행하고 원본과 확대 결과를 비교한 뒤 저장합니다.

<b>기술</b>&nbsp; `C#` `.NET 10` `Avalonia 12` `Magick.NET` `LibRaw` `PDFium` `Real-ESRGAN / Vulkan`<br>
<b>배포</b>&nbsp; [프&#8288;리&#8288;웨&#8288;어 (개&#8288;인·비&#8288;상&#8288;업&#8288;적 사&#8288;용)](https://github.com/deuxdoom/PICVIUM#license) · 소&#8288;스&nbsp;비&#8288;공&#8288;개 · Windows&nbsp;10/11&nbsp;x64<br>
<b>최신 버전</b>&nbsp; <a href="https://github.com/deuxdoom/PICVIUM/releases/latest"><img align="absmiddle" src="assets/generated/release-picvium.svg" alt="PICVIUM 최신 정식 릴리스"></a>

<a href="https://github.com/deuxdoom/PICVIUM"><img width="88" src="assets/ui/btn-repository.svg" alt="저장소"></a> <a href="https://github.com/deuxdoom/PICVIUM/releases/latest"><img width="88" src="assets/ui/btn-download.svg" alt="다운로드"></a> <a href="https://deuxdoom.github.io/PICVIUM/"><img width="88" src="assets/ui/btn-website.svg" alt="웹사이트"></a>

<br clear="right">

<a id="frame-doubler"></a>

### 04 · FrameDoubler

**콘솔 캡처 화면과 녹화 영상의 프레임 생성**

<a href="https://github.com/deuxdoom/FrameDoubler"><img align="right" width="396" src="assets/projects/04-frame-doubler.png" alt="캡처 미리보기와 NVIDIA VFG 설정, 프레임 통계를 함께 보여 주는 FrameDoubler 프로 모드"></a>

콘솔이 60Hz로 같은 화면을 두 번씩 보내면 중복을 먼저 걷어냅니다. 지원하는 GeForce RTX GPU에서 NVIDIA VFG나 DLSS로 서로 다른 두 화면 사이의 움직임을 만듭니다.

- 캡처 카드 입력을 보면서 녹화하거나, 카드 없이 기존 30fps 녹화본을 60fps로 변환합니다.
- [Veyra](https://github.com/Likely7/Veyra-NRVideo)와 [PushFPS](https://github.com/DosukaSOL/PushFPS)를 기반으로 개발했습니다. [프레임 생성 원리](#user-content-engineering)

<b>기술</b>&nbsp; `C++20` `Qt 6 / QML` `FFmpeg` `NVIDIA VFG` `DLSS`<br>
<b>배포</b>&nbsp; [오&#8288;픈&#8288;소&#8288;스 (GPL-3.0)](https://github.com/deuxdoom/FrameDoubler#license) · 소&#8288;스&nbsp;공&#8288;개 · Windows&nbsp;10/11&nbsp;x64<br>
<b>최신 버전</b>&nbsp; <a href="https://github.com/deuxdoom/FrameDoubler/releases/latest"><img align="absmiddle" src="assets/generated/release-frame-doubler.svg" alt="FrameDoubler 최신 정식 릴리스"></a>

<a href="https://github.com/deuxdoom/FrameDoubler"><img width="88" src="assets/ui/btn-repository.svg" alt="저장소"></a> <a href="https://github.com/deuxdoom/FrameDoubler/releases/latest"><img width="88" src="assets/ui/btn-download.svg" alt="다운로드"></a> <a href="https://deuxdoom.github.io/FrameDoubler/"><img width="88" src="assets/ui/btn-website.svg" alt="웹사이트"></a>

<br clear="right">

<a id="gamepad-tester"></a>

### 05 · GamePadTester

**스틱과 트리거 상태, 폴링레이트를 확인하는 게임패드 진단 도구**

<a href="https://github.com/deuxdoom/GamePadTester"><img align="right" width="396" src="assets/projects/05-gamepad-tester.png" alt="컨트롤러 배치와 스틱 궤적, 트리거 입력 막대가 보이는 GamePadTester"></a>

원시 입력값으로 스틱의 쏠림과 원형도, 스냅백을 확인합니다. 화면을 그리는 주기와 별개로 C++ 전용 스레드가 입력 보고서 사이의 시간 간격을 잽니다.

- Gamepadla 실측값과 비교하고 측정 결과를 이미지 카드로 저장할 수 있습니다.
- 기기에 따라 버튼, 진동, 모션 센서, 터치패드를 테스트합니다.

<b>기술</b>&nbsp; `Python` `PySide6` `C++20` `SDL3` `XInput` `HID`<br>
<b>배포</b>&nbsp; [프&#8288;리&#8288;웨&#8288;어 (개&#8288;인·업&#8288;무 용&#8288;도 무&#8288;료)](https://github.com/deuxdoom/GamePadTester#license) · 소&#8288;스&nbsp;비&#8288;공&#8288;개 · Windows&nbsp;10/11<br>
<b>최신 버전</b>&nbsp; <a href="https://github.com/deuxdoom/GamePadTester/releases/latest"><img align="absmiddle" src="assets/generated/release-gamepad-tester.svg" alt="GamePadTester 최신 정식 릴리스"></a>

<a href="https://github.com/deuxdoom/GamePadTester"><img width="88" src="assets/ui/btn-repository.svg" alt="저장소"></a> <a href="https://github.com/deuxdoom/GamePadTester/releases/latest"><img width="88" src="assets/ui/btn-download.svg" alt="다운로드"></a> <a href="https://deuxdoom.github.io/GamePadTester/"><img width="88" src="assets/ui/btn-website.svg" alt="웹사이트"></a>

<br clear="right">

<a id="steam-slice"></a>

### 06 · SteamSlice

**Steam 창작마당 전시대에 이어지는 다섯 장의 GIF**

<a href="https://github.com/deuxdoom/SteamSlice"><img align="right" width="396" src="assets/projects/06-steam-slice.png" alt="다섯 조각의 미리보기와 파일 크기를 보여 주는 SteamSlice"></a>

동영상에서 구간을 고르거나 GIF를 엽니다. Steam 프로필 전시대의 칸 사이 간격 4px을 계산해 다섯 조각이 한 장면처럼 이어지게 만듭니다.

- 폭 188px인 다섯 조각을 미리 보고 각각의 파일 크기를 확인합니다.
- PC에서 GIF를 압축하고, 용량이 한도를 넘으면 색상 수와 프레임 수를 차례로 줄입니다.

<b>기술</b>&nbsp; `Python` `PyQt6` `Gifsicle` `FFmpeg` `PyInstaller`<br>
<b>배포</b>&nbsp; [오&#8288;픈&#8288;소&#8288;스 (GPL-3.0)](https://github.com/deuxdoom/SteamSlice#license) · 소&#8288;스&nbsp;공&#8288;개 · Windows&nbsp;10/11&nbsp;x64<br>
<b>최신 버전</b>&nbsp; <a href="https://github.com/deuxdoom/SteamSlice/releases/latest"><img align="absmiddle" src="assets/generated/release-steam-slice.svg" alt="SteamSlice 최신 정식 릴리스"></a>

<a href="https://github.com/deuxdoom/SteamSlice"><img width="88" src="assets/ui/btn-repository.svg" alt="저장소"></a> <a href="https://github.com/deuxdoom/SteamSlice/releases/latest"><img width="88" src="assets/ui/btn-download.svg" alt="다운로드"></a> <a href="https://deuxdoom.github.io/SteamSlice/"><img width="88" src="assets/ui/btn-website.svg" alt="웹사이트"></a>

<br clear="right">

<a id="shadowplay-notifier"></a>

### 07 · ShadowPlay Notifier

**보조 모니터에서 확인하는 녹화 상태**

<a href="https://github.com/deuxdoom/Shadowplay-Notifier"><img align="right" width="396" src="assets/projects/07-shadowplay-notifier.png" alt="시계와 날씨, 재생 중인 곡을 표시하는 ShadowPlay Notifier 대기 화면"></a>

ShadowPlay, AVerMedia Streaming Center, Veyra로 녹화하는 동안 경과 시간과 파일 크기, 디스크 여유 공간을 표시합니다.

- 파일 크기가 늘어나는지, 쓰기용으로 열려 있는지 확인해 녹화를 감지합니다. 영상 파일은 그대로 둡니다.
- 녹화하지 않을 때는 시계와 날씨, 재생 중인 곡을 보여 줍니다.

<b>기술</b>&nbsp; `Python` `Tkinter` `PyInstaller` `Open-Meteo`<br>
<b>배포</b>&nbsp; [오&#8288;픈&#8288;소&#8288;스 (MIT)](https://github.com/deuxdoom/Shadowplay-Notifier#license) · 소&#8288;스&nbsp;공&#8288;개 · Windows&nbsp;10+<br>
<b>최신 버전</b>&nbsp; <a href="https://github.com/deuxdoom/Shadowplay-Notifier/releases/latest"><img align="absmiddle" src="assets/generated/release-shadowplay-notifier.svg" alt="ShadowPlay Notifier 최신 정식 릴리스"></a>

<a href="https://github.com/deuxdoom/Shadowplay-Notifier"><img width="88" src="assets/ui/btn-repository.svg" alt="저장소"></a> <a href="https://github.com/deuxdoom/Shadowplay-Notifier/releases/latest"><img width="88" src="assets/ui/btn-download.svg" alt="다운로드"></a> <a href="https://deuxdoom.github.io/Shadowplay-Notifier/"><img width="88" src="assets/ui/btn-website.svg" alt="웹사이트"></a>

<br clear="right">

<a id="ai-agents-usage-monitor"></a>

### 08 · AI Agents Usage Monitor

**Windows 트레이에서 확인하는 Claude·Codex 사용 한도**

<a href="https://github.com/deuxdoom/usage-monitor-for-claude"><img align="right" width="396" src="assets/projects/08-ai-agents-usage-monitor.png" alt="AI Agents Usage Monitor의 상세 팝업과 한 줄 표시 모드"></a>

[Jens Duttke의 usage-monitor-for-claude](https://github.com/jens-duttke/usage-monitor-for-claude)를 포크해 Codex 지원, 시계 옆 한 줄 표시 모드, 파일을 검증하는 앱 내 업데이트를 추가했습니다.

- 세션·주간 한도와 초기화 시점, 남은 크레딧을 확인할 수 있습니다.
- 계정 전체의 사용 한도와 이 PC의 세션 기록에서 계산한 모델별 토큰 수를 구분해 보여 줍니다.

<b>기술</b>&nbsp; `Python` `pywebview` `pystray` `PyInstaller` `C#`<br>
<b>배포</b>&nbsp; [오&#8288;픈&#8288;소&#8288;스 (MIT)](https://github.com/deuxdoom/usage-monitor-for-claude#license) · 소&#8288;스&nbsp;공&#8288;개 · Windows&nbsp;10/11&nbsp;x64<br>
<b>최신 버전</b>&nbsp; <a href="https://github.com/deuxdoom/usage-monitor-for-claude/releases/latest"><img align="absmiddle" src="assets/generated/release-ai-agents-usage-monitor.svg" alt="AI Agents Usage Monitor 최신 정식 릴리스"></a>

<a href="https://github.com/deuxdoom/usage-monitor-for-claude"><img width="88" src="assets/ui/btn-repository.svg" alt="저장소"></a> <a href="https://github.com/deuxdoom/usage-monitor-for-claude/releases/latest"><img width="88" src="assets/ui/btn-download.svg" alt="다운로드"></a> <a href="https://deuxdoom.github.io/usage-monitor-for-claude/"><img width="88" src="assets/ui/btn-website.svg" alt="웹사이트"></a>

<br clear="right">

<sub>상표는 각 소유자에게 속합니다. 위 앱들은 독립적으로 개발했으며 해당 기업과 제휴하거나 승인을 받지 않았습니다.</sub>

<a id="toolbox"></a>

## 사용 기술

| 분야 | 기술과 적용 사례 |
|:---|:---|
| **데&#8288;스&#8288;크&#8288;톱&nbsp;UI** | Python · PyQt6 [01](#user-content-tver-downloader) [06](#user-content-steam-slice) · PySide6 [02](#user-content-chzzk-downloader) [05](#user-content-gamepad-tester) · Tkinter [07](#user-content-shadowplay-notifier) · pywebview [08](#user-content-ai-agents-usage-monitor) |
| **네&#8288;이&#8288;티&#8288;브&nbsp;코&#8288;드** | C++20 · Qt 6 / QML [04](#user-content-frame-doubler) · SDL3 / XInput / HID [05](#user-content-gamepad-tester) |
| **이&#8288;미&#8288;지&nbsp;처&#8288;리** | C# · .NET 10 · Avalonia · Magick.NET · LibRaw · PDFium · Vulkan [03](#user-content-picvium) |
| **영&#8288;상&nbsp;처&#8288;리** | FFmpeg [01](#user-content-tver-downloader) [02](#user-content-chzzk-downloader) [04](#user-content-frame-doubler) [06](#user-content-steam-slice) · NVENC [01](#user-content-tver-downloader) [02](#user-content-chzzk-downloader) · NVIDIA VFG / DLSS [04](#user-content-frame-doubler) |
| **자&#8288;동&#8288;화** | [SteamSlice CLI](#user-content-steam-slice) · [사용량 알림과 이벤트 명령](#user-content-ai-agents-usage-monitor) · [프로필 자동 갱신](.github/workflows/refresh-data.yml) |

<a id="insights"></a>

## 배포 통계

대표작 8개의 배포 기록입니다. 다운로드 수는 GitHub 릴리스에 첨부한 파일 기준이며 중복 다운로드도 포함합니다.

<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 640px)" srcset="assets/generated/insights-compact.svg#still">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/generated/insights.svg#still">
  <source media="(max-width: 640px)" srcset="assets/generated/insights-compact.svg">
  <img src="assets/generated/insights.svg" width="100%" alt="누적 릴리스 수, 앱별 배포 파일 다운로드 수, 최근 12개월의 월별 릴리스 수">
</picture>

<a id="releases"></a>

## 최신 릴리스

공개 프로젝트를 최근 배포 순으로 모았습니다. 오른쪽 위 번호는 대표작 순서입니다. 포크 중에는 별도로 배포하는 [08 · AI Agents Usage Monitor](#user-content-ai-agents-usage-monitor)만 포함합니다.

<!-- releases:start -->

<a href="https://github.com/deuxdoom/MDViewer/releases/latest"><img src="assets/generated/releases/mdviewer.svg" width="276" alt="MDViewer: 최신 정식 릴리스 v0.0.1, 2026-12-21(UTC)"></a>
<a href="https://github.com/deuxdoom/ShellTidy/releases/latest"><img src="assets/generated/releases/shell-tidy.svg" width="276" alt="ShellTidy: 최신 정식 릴리스 v0.0.4, 2026-12-21(UTC)"></a>
<a href="https://github.com/deuxdoom/FrameDoubler/releases/latest"><img src="assets/generated/releases/frame-doubler.svg" width="276" alt="FrameDoubler: 최신 정식 릴리스 v3.2.11, 2026-12-19(UTC)"></a>
<a href="https://github.com/deuxdoom/ResetCast/releases/latest"><img src="assets/generated/releases/reset-cast.svg" width="276" alt="ResetCast: 최신 정식 릴리스 v1.0.1, 2026-12-15(UTC)"></a>
<a href="https://github.com/deuxdoom/ImageUpscaler/releases/latest"><img src="assets/generated/releases/image-upscaler.svg" width="276" alt="ImageUpscaler: 최신 정식 릴리스 v1.0.2, 2026-12-13(UTC)"></a>
<a href="https://github.com/deuxdoom/PICVIUM/releases/latest"><img src="assets/generated/releases/picvium.svg" width="276" alt="PICVIUM: 최신 정식 릴리스 v1.0.7, 2026-12-13(UTC)"></a>
<a href="https://github.com/deuxdoom/SteamSlice/releases/latest"><img src="assets/generated/releases/steam-slice.svg" width="276" alt="SteamSlice: 최신 정식 릴리스 v1.1.0, 2026-12-13(UTC)"></a>
<a href="https://github.com/deuxdoom/GamePadTester/releases/latest"><img src="assets/generated/releases/gamepad-tester.svg" width="276" alt="GamePadTester: 최신 정식 릴리스 v3.2.3, 2026-12-12(UTC)"></a>
<a href="https://github.com/deuxdoom/usage-monitor-for-claude/releases/latest"><img src="assets/generated/releases/ai-agents-usage-monitor.svg" width="276" alt="AI Agents Usage Monitor: 최신 정식 릴리스 v3.9.1, 2026-12-11(UTC)"></a>
<a href="https://github.com/deuxdoom/TVerDownloader/releases/latest"><img src="assets/generated/releases/tver-downloader.svg" width="276" alt="TVer Downloader: 최신 정식 릴리스 v4.5.5, 2026-12-08(UTC)"></a>
<a href="https://github.com/deuxdoom/Shadowplay-Notifier/releases/latest"><img src="assets/generated/releases/shadowplay-notifier.svg" width="276" alt="ShadowPlay Notifier: 최신 정식 릴리스 v2.7.5, 2026-12-07(UTC)"></a>
<a href="https://github.com/deuxdoom/ChzzkDownloader/releases/latest"><img src="assets/generated/releases/chzzk-downloader.svg" width="276" alt="ChzzkDownloader: 최신 정식 릴리스 v1.0.11, 2026-12-04(UTC)"></a>
<a href="https://github.com/deuxdoom/PARANORMASIGHT-KR-Patch/releases/latest"><img src="assets/generated/releases/paranormasight-kr-patch.svg" width="276" alt="PARANORMASIGHT-KR-Patch: 최신 정식 릴리스 file23-v1.0.1, 2026-11-29(UTC)"></a>
<a href="https://github.com/deuxdoom/APEXGIFMAKER/releases/latest"><img src="assets/generated/releases/apexgifmaker.svg" width="276" alt="APEX GIF MAKER: 최신 정식 릴리스 v3.2.0, 2026-11-18(UTC)"></a>
<a href="https://github.com/deuxdoom/VideoBatchConverter/releases/latest"><img src="assets/generated/releases/video-batch-converter.svg" width="276" alt="VideoBatchConverter: 최신 정식 릴리스 v3.0.0, 2026-11-17(UTC)"></a>

<!-- releases:end -->

<sub>날짜는 UTC 기준입니다. 정식 버전이 있으면 해당 릴리스로 연결하며, 더 최근에 나온 사전 버전은 “pre”로 표시합니다. <a href=".github/workflows/refresh-data.yml">GitHub Actions가 6시간마다 갱신을 확인합니다.</a></sub>

<a id="engineering"></a>

## 구현 사례

### 60Hz 입력이 30fps로 보일 때

30fps 게임을 60Hz로 출력하면 같은 화면이 두 번씩 들어올 수 있습니다. [FrameDoubler](https://github.com/deuxdoom/FrameDoubler#how-it-works)는 중복을 제거하고 서로 다른 두 화면 사이에서 물체가 어디에 있었을지 추정합니다. 두 줄에서 점의 위치가 어떻게 바뀌는지 비교해 보세요.

<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 640px)" srcset="assets/engineering-ko-compact.svg#still">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/engineering-ko.svg#still">
  <source media="(max-width: 640px)" srcset="assets/engineering-ko-compact.svg">
  <img src="assets/engineering-ko.svg" width="100%" alt="위쪽은 같은 위치를 두 번씩 보여 주고 아래쪽은 원본 프레임 사이에 새로운 위치를 만들어 넣습니다.">
</picture>

### 업데이트 실패 시 복구 절차

[ShadowPlay Notifier](https://github.com/deuxdoom/Shadowplay-Notifier/blob/main/README.md)는 실행 중인 앱을 닫기 전에 새 파일의 크기와 SHA-256을 확인합니다. 파일 교체나 재실행에 실패하면 이전 실행 파일로 복구합니다. 설정과 로그는 유지됩니다.

<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 640px)" srcset="assets/update-flow-ko-compact.svg#still">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/update-flow-ko.svg#still">
  <source media="(max-width: 640px)" srcset="assets/update-flow-ko-compact.svg">
  <img src="assets/update-flow-ko.svg" width="100%" alt="다운로드, 검증, 파일 교체, 재실행 순서로 진행하며 교체나 재실행에 실패하면 백업으로 복원합니다.">
</picture>

### 입력 간격 측정과 로컬 이미지 처리

- [GamePadTester](https://github.com/deuxdoom/GamePadTester#polling-rate)는 화면을 그리는 동안에도 입력 간격을 잴 수 있도록 C++ 전용 스레드에서 HID 보고서의 도착 시각을 기록합니다.
- [PICVIUM](https://github.com/deuxdoom/PICVIUM/blob/main/README.md)은 Vulkan GPU를 확인한 뒤 PC에서 Real-ESRGAN을 실행합니다. 원본과 결과를 비교하고 새 파일로 저장할 수 있습니다.

<a id="connect"></a>

## 연락과 지원

버그나 기능 제안은 Issues를 열어 둔 프로젝트의 해당 탭에서 받습니다. 오류를 알려 주실 때는 앱 버전과 Windows 빌드를 함께 적어 주세요.

[전체 저장소](https://github.com/deuxdoom?tab=repositories) · [Mastodon](https://mastodon.social/@deuxdoom) · [GitHub Sponsors](https://github.com/sponsors/deuxdoom)

<details>
<summary>프로젝트별 웹사이트</summary>

[TVer Downloader](https://deuxdoom.github.io/TVerDownloader/) · [ChzzkDownloader](https://deuxdoom.github.io/ChzzkDownloader/) · [PICVIUM](https://deuxdoom.github.io/PICVIUM/) · [FrameDoubler](https://deuxdoom.github.io/FrameDoubler/) · [GamePadTester](https://deuxdoom.github.io/GamePadTester/) · [SteamSlice](https://deuxdoom.github.io/SteamSlice/) · [ShadowPlay Notifier](https://deuxdoom.github.io/Shadowplay-Notifier/) · [AI Agents Usage Monitor](https://deuxdoom.github.io/usage-monitor-for-claude/)

</details>

<div align="center">

<img src="assets/footer.svg" width="100%" alt="DEUXDOOM">

<sub><a href="#user-content-top">맨 위로 ↑</a></sub>

</div>

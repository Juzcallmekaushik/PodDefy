<p align="center">
  <img src="assets/banner.png" alt="PodDefy — The AirPods Experience, Now on Windows" width="100%">
</p>

<p align="center">
  <a href="https://github.com/Juzcallmekaushik/PodDefy/releases/latest"><img src="https://img.shields.io/github/v/release/Juzcallmekaushik/PodDefy?label=Latest&color=18181b&labelColor=27272a&style=flat-square" alt="Latest Release"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-18181b?labelColor=27272a&style=flat-square" alt="Windows 10 and 11">
  <a href="https://github.com/Juzcallmekaushik/PodDefy/releases"><img src="https://img.shields.io/github/downloads/Juzcallmekaushik/PodDefy/total?style=flat-square&label=Downloads&color=18181b&labelColor=27272a" alt="Downloads"></a>
</p>

<p align="center">
  <a href="https://github.com/Juzcallmekaushik/PodDefy/releases/latest"><strong>Download</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="#features">Features</a>
  &nbsp;&middot;&nbsp;
  <a href="#supported-models">Supported Models</a>
  &nbsp;&middot;&nbsp;
  <a href="#faq">FAQ</a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/Juzcallmekaushik/PodDefy/issues">Issues</a>
</p>

<br>

PodDefy is a lightweight native Windows app that brings Apple AirPods battery levels, connection popups, and quick audio controls to Windows 10 and 11. Everything is self-contained, so you don't need to install `.NET` or any third-party drivers.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/dashboard-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/dashboard-light.png">
    <img src="assets/dashboard-dark.png" alt="PodDefy Dashboard" width="100%">
  </picture>
</p>

<details>
<summary>View both Light & Dark themes</summary>
<br>
<p align="center">
  <img src="assets/dashboard-dark.png" alt="PodDefy Dark Theme" width="49%">
  <img src="assets/dashboard-light.png" alt="PodDefy Light Theme" width="49%">
</p>
</details>

https://github.com/user-attachments/assets/ff011a70-16e0-408b-b910-504acfb4461f

## Download

Grab the latest build from the **[Releases page](https://github.com/Juzcallmekaushik/PodDefy/releases/latest)**:

- **`PodDefy-Setup-x64.exe`** (Recommended) — Standard Windows installer with Start Menu shortcuts and an option to start with Windows.
- **`PodDefy-win-x64.zip`** — Portable build. Extract and run `PodDefy.exe` directly.

Pair your AirPods in **Windows Settings > Bluetooth & devices** first, then open PodDefy.

## Features

- **Live battery levels** — Left, Right, and Case percentages with charging indicators, plus a compact battery ring in your system tray and low-battery alerts.
- **Connection popup** — Slides up above the taskbar when your AirPods connect or when you open the case nearby.
- **Audio controls** — Adjust master volume, left/right stereo balance, mic level, default output/input routing, and switch between Stereo and Hands-Free audio profiles.
- **Media automation** — Automatically pauses Spotify, YouTube, or VLC when you disconnect or take your AirPods out.
- **Per-device settings** — Custom device names, icon overrides, and saved volume levels for each pair you own.
- **Light & dark themes** — Follows your Windows theme automatically, or switch manually whenever you want.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/popup-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/popup-light.png">
    <img src="assets/popup-dark.png" alt="PodDefy Connection Popup" width="340">
  </picture>
  <br>
  <sub>Floating connection popup above the Windows taskbar</sub>
</p>

## Supported Models

| Lineup | Models |
| :--- | :--- |
| **AirPods** | AirPods (1st, 2nd, 3rd Gen), AirPods 4, AirPods 4 (ANC) |
| **AirPods Pro** | AirPods Pro (1st Gen), AirPods Pro (2nd Gen Lightning & USB-C), AirPods Pro (3rd Gen) |
| **AirPods Max** | AirPods Max (Lightning & USB-C) |

## FAQ

<details>
<summary>Windows SmartScreen says "Windows protected your PC" — is this safe?</summary>
<br>
Yes. PodDefy isn't signed with a paid EV certificate yet, so Windows SmartScreen flags new downloads by default. Click <strong>More info</strong> and then <strong>Run anyway</strong>.
</details>

<details>
<summary>My AirPods aren't showing up or battery stays blank.</summary>
<br>
Make sure Bluetooth is enabled and your AirPods are paired in Windows Bluetooth settings. Opening the case lid near your PC usually triggers a fresh battery update right away. If it still doesn't show up, run <code>PodDefy.exe --console</code> and include the output in a bug report.
</details>

<details>
<summary>How do I make PodDefy launch at startup?</summary>
<br>
Check <strong>Start PodDefy automatically with Windows</strong> during installation, or turn on <strong>Start with Windows</strong> inside PodDefy's settings.
</details>

## Feedback & Bugs

Found a bug or want to suggest something? Open an issue on the [Issues tab](https://github.com/Juzcallmekaushik/PodDefy/issues).

---

<sub>&copy; 2026 Kaushik Reddy. Apple, AirPods, AirPods Pro, and AirPods Max are trademarks of Apple Inc.</sub>

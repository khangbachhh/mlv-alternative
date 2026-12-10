# MLV — Real-Time Key, BPM, Live Chords & MIDI Export

<p align="center">
  <img src="https://img.shields.io/badge/Stable%20Release-v1.0.5-34d399?style=flat-square" alt="Stable Release v1.0.5" />
  <img src="https://img.shields.io/badge/Coming%20Next-v1.1.0%20(7th%20Chords%20%2B%20MIDI)-ff6b4a?style=flat-square" alt="Coming Next v1.1.0" />
  <img src="https://img.shields.io/badge/Platform-macOS%20Universal%20%7C%20Windows%20x64%2Fx86%2FARM64-38bdf8?style=flat-square" alt="Platforms" />
  <img src="https://img.shields.io/badge/Price-100%25%20Free%20%C2%B7%20Offline%20C%2B%2B20-ffb347?style=flat-square" alt="100% Free" />
</p>

**English** · [Tiếng Việt](#tiếng-việt)

**MLV** (`v1.0.5` stable · `v1.1.0` coming next) is a lightweight native C++20 desktop analyzer for **macOS** and **Windows** that detects **musical key (Camelot / Major–Minor)**, **rock-solid tempo (BPM)**, **A4 tuning offset (cents)**, **6 compatible harmonic mixes**, and an **84-note spectrum (C1–B7)** in real time or directly from audio files.

It is **100% free**, works out of the box with no account, zero cloud upload, zero telemetry, and floats cleanly above any DAW without stealing keyboard or MIDI focus.

<p align="center">
  <a href="https://imbartist.pages.dev/mlv/">
    <img src="https://imbartist.pages.dev/mlv/assets/mlv_showcase_v11.png" alt="MLV Studio HUD & Compact Pill Preview (including upcoming v1.1.0 7th Chords & MIDI Export)" width="880" />
  </a>
</p>

---

## Why MLV?

| Feature | **MLV (Free Desktop App)** | Paid Real-Time Key/BPM Tools | Online Web Chord/BPM Uploaders |
|---|---|---|---|
| **Price & Account** | **100% Free**, no login or paywall | Paid subscription / license | Free tiers with limits / ads |
| **Audio Privacy** | **100% offline local C++20 DSP** | Offline | Must upload audio / wait in queue |
| **Live DAW / System Capture** | macOS 14.2+ per-app/system & Win WASAPI | Yes | No |
| **Compact Pill + Studio HUD** | `580px` pill + 84-note spectrum, **0 DAW focus steal** | Varies | Browser tab only |
| **Batch Offline Analysis** | Drag & drop up to 200 files + **UTF-8 CSV export** | Often separate app | Slow 1-by-1 upload |
| **Chords & MIDI *(v1.1.0)* ** | **60-class chords (`7`, `maj7`, `m7`) + 1-click `.mid` export** | No MIDI chord export | Often lacks voice-led 7th MIDI |

---

## Coming Next: `v1.1.0` Preview *(In Final Pre-Release Testing)*

> Current auto-updater & download links remain on **`v1.0.5`** until `v1.1.0` rolls out.

* **Live Chord Progression (60 Classes incl. `7 / maj7 / m7`):** Hybrid **NNLS harmonic deconvolution + causal INT8 TCN + Viterbi tracker** captures real-time chords (`Am7 → Dm7 → Fmaj7 → E7`) and highlights active diatonic scale degrees cleanly.
* **1-Click Tempo-Synced MIDI Export (`Export MIDI`):** Exports clean, voice-led 4-note chord progressions (`.mid`) locked to detected BPM — ready to drag straight into **FL Studio, Ableton Live, or Logic Pro**.
* **Vocal-Safe Tempo Locking & LogCQT Sub-Bass:** Eliminates `0.1–0.5 BPM` drift when vocals or new instruments enter, improves sub-bass Key tracking via LogCQT, and recovers smoothly across breakdown → drop transitions in Spot 32s mode.
* **Outer Quick Quit (`×`) Carried Over:** Both Compact Pill (`580px`) and Expanded Studio HUD retain the dedicated `×` button (`Cmd+Q` / `Ctrl+Q`).

---

## Download (`v1.0.5` — Current Stable)

* **What's included in `v1.0.5`:** outer **Quick Quit (`×`)** button with anti-misclick divider and Crimson Rose hover glow on both Compact Pill (`580px`) and Expanded Studio HUD (`Cmd+Q` / `Ctrl+Q`), upgraded Spot Mode Key & Tempo accuracy, 84-note spectrum, 200-file batch CSV export, and automatic in-app update checks.

Download from the official website **[imbartist.pages.dev/mlv](https://imbartist.pages.dev/mlv)** or directly from [GitHub Releases](https://github.com/khangbachhh/mlv-alternative/releases/latest):

| Platform | Installer / Package | Notes |
|---|---|---|
| **macOS** *(Apple Silicon + Intel)* | [`MLV_Setup_macOS.pkg`](https://github.com/khangbachhh/mlv-alternative/releases/latest/download/MLV_Setup_macOS.pkg) | Standard installer to `/Applications` |
| **Windows 64-bit (`x64`)** *(Installer)* | [`MLV_Setup_Windows_x64.exe`](https://github.com/khangbachhh/mlv-alternative/releases/latest/download/MLV_Setup_Windows_x64.exe) | Per-user install, no Admin rights required |
| **Windows 64-bit (`x64`)** *(Portable)* | [`MLV_Windows_x64_UNSIGNED-DEV.zip`](https://github.com/khangbachhh/mlv-alternative/releases/latest/download/MLV_Windows_x64_UNSIGNED-DEV.zip) | Extract and run `MLV.exe` directly |
| **Windows 32-bit (`x86`)** *(Installer)* | [`MLV_Setup_Windows_x86.exe`](https://github.com/khangbachhh/mlv-alternative/releases/latest/download/MLV_Setup_Windows_x86.exe) | 32-bit Windows 7 / 8 / 10 / 11 installer |
| **Windows 32-bit (`x86`)** *(Portable)* | [`MLV_Windows_x86_UNSIGNED-DEV.zip`](https://github.com/khangbachhh/mlv-alternative/releases/latest/download/MLV_Windows_x86_UNSIGNED-DEV.zip) | Extract and run 32-bit `MLV.exe` directly |
| **Windows ARM64 (`arm64`)** *(Installer)* | [`MLV_Setup_Windows_arm64.exe`](https://github.com/khangbachhh/mlv-alternative/releases/latest/download/MLV_Setup_Windows_arm64.exe) | Native ARM64 for Snapdragon / ARM PCs |
| **Windows ARM64 (`arm64`)** *(Portable)* | [`MLV_Windows_arm64_UNSIGNED-DEV.zip`](https://github.com/khangbachhh/mlv-alternative/releases/latest/download/MLV_Windows_arm64_UNSIGNED-DEV.zip) | Extract and run native ARM64 `MLV.exe` |

### Version History & Previous Releases
* **Patch bumps within the same `X.Y` line** (`1.0.0` → `1.0.1`, `1.1.0` → `1.1.1`) keep only the latest patch for that line.
* **Generation lines (`1.0`, `1.1`, `2.1`, ...)** are permanently archived on [GitHub Releases](https://github.com/khangbachhh/mlv-alternative/releases) and **[imbartist.pages.dev/mlv/#lich-su](https://imbartist.pages.dev/mlv/#lich-su)** using each line's latest patch so older generations remain downloadable anytime.

---

## Security, Privacy & SHA-256 Verification (`v1.0.5`)

Because MLV is free and community-distributed without a paid Apple Developer / Authenticode certificate yet (`UNSIGNED-DEV` builds), you can verify exact installer integrity before running:

* **Zero network audio & zero tracking:** All DSP runs locally in C++20. The only optional network requests are explicit update manifest checks (verified via embedded **Ed25519 signature + SHA-256**) and user-submitted feedback.
* **In-app auto-updater trust:** Every update downloaded inside MLV is checked against the Ed25519-signed [`deploy/version_1x.json`](deploy/version_1x.json) SHA-256 digest before launch.

| Official `v1.0.5` Installer | SHA-256 Digest |
|---|---|
| `MLV_Setup_macOS.pkg` | `efaadea47b0a7bc3264dd7c5291eb6b12840e808945a503c317bd75cc2384235` |
| `MLV_Setup_Windows_x64.exe` | `988ea34610c9e2fa6c86b303dc0b0cd396ca0d19d44e836261057b00e392b13a` |
| `MLV_Setup_Windows_x86.exe` | `8afd8769766beed2e1a8666abf62609f1a13485f1549a1d54467320af205b17f` |
| `MLV_Setup_Windows_arm64.exe` | `8d4bafb80ad735f40863dddaab795ba6d901f37a6822060d054bf8b006ba852e` |

---

## Compatibility

### macOS
* **CPU:** Universal Binary (`arm64` + `x86_64`) — runs natively on both **Apple Silicon (M1 / M2 / M3 / M4…)** and **Intel Macs** with no Rosetta 2.
* **macOS 14.2 (Sonoma) or later:** all features work out of the box, including **system-wide audio capture** and **per-app capture** (Ableton, Logic, Chrome, Spotify…) with **no virtual audio driver required**.
* **macOS 13.0 (Ventura) – 14.1:** supports **offline file analysis** and **Input / BlackHole** capture *(system/per-app audio capture requires macOS 14.2+)*.
* **macOS 12 and earlier:** not supported.

### Windows
* **OS & Architecture:** **Windows 7 / 8 / 8.1 / 10 / 11** across **64-bit (`x64`)**, **32-bit (`x86`)**, and **native ARM64 (`arm64`)**.
* **Standalone:** zero extra runtime dependencies (no `.NET` or `Visual C++ Redistributable` required).
* **Windows N / KN:** launches normally; real-time WASAPI capture and **WAV / AIFF** decoding work standalone. Decoding **MP3 / FLAC / M4A** requires Microsoft's **Media Feature Pack** *(pre-installed on Home/Pro editions)*.
* **Audio sources:** captures **Default Output**, any selected **Output Device (WASAPI Loopback)**, or **Input Device**.
* **DAWs using ASIO:** if your DAW locks audio output with **ASIO Exclusive**, switch to **FL Studio ASIO / WASAPI Shared**, enable soundcard loopback, or select an Input device in MLV.
* **In-App Feedback & Bug Report:** click the speech-bubble icon in the top bar (or System Tray / Donate footer) to send bug reports or feature requests directly from macOS or Windows without logging into GitHub. Startup diagnostics on Windows are saved to `%LOCALAPPDATA%\MLV\mlv_crash.log`.

---

## Installation Guide

### macOS
1. Open `MLV_Setup_macOS.pkg` and install `MLV.app` into `/Applications`.
2. On first launch (unsigned community build): right-click `MLV.app` in `/Applications` → choose **Open**, or go to **System Settings → Privacy & Security → Open Anyway**.
3. When measuring system audio for the first time, allow **System Audio Recording** *(and **Microphone** if using a hardware input)* in **System Settings → Privacy & Security**.

### Windows
* **Installer:** run `MLV_Setup_Windows_x64.exe` → click **Install** *(supports clean uninstall via Settings → Apps)*.
* **Portable:** extract the `.zip` archive and run `MLV.exe` directly.
* If **Windows SmartScreen** appears, click **More info** → **Run anyway**. *(If Windows 11 **Smart App Control** is active and blocking unsigned binaries, turn it off or wait for a signed build.)*

---

## Quick Usage & Shortcuts

* **On-Demand — Spot 32s (default):** `0% CPU` while idle. Press **Measure** (`Cmd+M` / `Ctrl+M`) to sample up to 32 seconds and auto-lock (`LOCKED`); after `20%`, click **Lock** to finish early.
* **Continuous (`Auto`):** real-time continuous tracking (`Hold / Resume`).
* **Offline File Analysis & CSV Export:** drag & drop or click **Open File** (`Cmd+O` / `Ctrl+O`) for **WAV, MP3, FLAC, AIFF, M4A**; keeps up to **200 tracks** and exports UTF-8 via **Export CSV** (`Cmd+S` / `Ctrl+S`).
* **One-Click Copy & Memory:** click **Key**, **BPM**, or any of the **6 compatible harmonic tiles** to copy; switch `Sharps / Flats / Camelot`; halve/double BPM (`÷2`, `×2`); pin above DAW; collapse to **Compact Pill** (`Cmd+E` / `Ctrl+E`). Notation, mode, window position, UI scale (Windows), and Donate language preference (`EN | VI`, auto-detected from OS) persist automatically.

### Keyboard Shortcuts

| Action | macOS | Windows |
|---|---|---|
| Measure / Lock / Hold | `Cmd + M` | `Ctrl + M` |
| Toggle On-Demand / Auto | `Cmd + D` | `Ctrl + D` |
| Open audio files | `Cmd + O` | `Ctrl + O` |
| Export list to CSV | `Cmd + S` | `Ctrl + S` |
| Collapse / Expand UI | `Cmd + E` | `Ctrl + E` |
| Copy full Key + BPM tag | `Cmd + T` | `Ctrl + T` |
| Show / Hide floating window | `Cmd + L` | `Ctrl + L` |
| Reset analysis | `Cmd + R` | `Ctrl + R` |
| Open Donate & Updates sheet | `Cmd + K` | `Ctrl + K` |
| Quit MLV | `Cmd + Q` | `Ctrl + Q` |
| Zoom UI / Reset zoom | — | `Ctrl +` / `Ctrl -` / `Ctrl 0` |

---

## Support the Author (Voluntary Donation)

MLV is 100% free. If it helps your workflow, you can buy the author a coffee via the **Donate** button in the app or below:

* **Ko-fi (PayPal / International Card):** https://ko-fi.com/khangbachhh
* **MoMo / VietQR (Vietnam Bank):** `PSP2633711500000132` — `PHAM KHANG BACH`

---

## Tiếng Việt

[Back to English](#mlv--real-time-key-bpm-live-chords--midi-export)

**MLV** (`v1.0.5` ổn định hiện tại · `v1.1.0` sắp ra mắt) là ứng dụng desktop C++20 gọn nhẹ cho **macOS** và **Windows**, nhận diện **tông nhạc (Camelot / Major–Minor)**, **BPM**, **độ lệch A4 (cents)**, **6 gợi ý hòa âm** và **phổ 84 nốt (C1–B7)** theo thời gian thực hoặc kéo thả file **WAV, MP3, FLAC, AIFF, M4A** (lưu 200 bài, xuất CSV UTF-8), **miễn phí 100%** và ghim nổi không cướp focus DAW.

* **Sắp mở trong bản `v1.1.0`:**
  * **Live Chord Progression (60 lớp, gồm cả hợp âm `7 / maj7 / m7`):** Hybrid **NNLS + AI INT8 TCN + Viterbi** bắt hợp âm theo thời gian thực mượt & đầy đủ hơn.
  * **Xuất file MIDI theo tempo (1-Click Export MIDI):** Xuất file `.mid` xếp sẵn voicing 4 nốt kéo thẳng vào **FL Studio / Ableton / Logic**.
  * **Khóa Tempo chống lệch Vocal & LogCQT Sub-Bass:** Hết nhảy `0.1–0.5 BPM` khi vocal/nhạc cụ vào, bắt Key sub-bass sâu & phục hồi mượt qua breakdown → drop.
  * Giữ nguyên **nút tắt nhanh `×` bên ngoài** (`Cmd+Q` / `Ctrl+Q`) của bản `v1.0.5`.
* **Trang tải chính thức:** [imbartist.pages.dev/mlv](https://imbartist.pages.dev/mlv) · [GitHub Releases](https://github.com/khangbachhh/mlv-alternative/releases/latest) · [Lịch sử bản cũ](https://imbartist.pages.dev/mlv/#lich-su) *(mỗi nhánh `1.0`, `1.1`, `2.1`… được lưu vĩnh viễn theo bản vá `.Z` mới nhất của nhánh đó)*
* **Tương thích:** macOS `14.2+` thu toàn hệ thống / từng app không cần driver ảo (`13.0–14.1` dùng offline & Input/BlackHole; chạy native cả Apple Silicon & Intel); Windows `7/8/8.1/10/11` cho cả `x64` (64-bit), `x86` (32-bit) và `ARM64` native, độc lập không cần `.NET`/`VC++` *(Windows N/KN đọc MP3/FLAC/M4A cần Media Feature Pack)*. Hộp thoại **Góp ý / Báo lỗi** có sẵn ngay trong cả app macOS và Windows.
* **Cài đặt nhanh:** macOS mở `MLV_Setup_macOS.pkg` (nếu chặn lần đầu: chuột phải `MLV.app` → **Open** hoặc **Privacy & Security → Open Anyway**); Windows chọn `MLV_Setup_Windows_x64.exe` / `x86.exe` / `arm64.exe` hoặc giải nén `.zip` (nếu hiện SmartScreen: **More info → Run anyway**).
* **Ủng hộ tác giả (tự nguyện):** **MoMo / VietQR** `PSP2633711500000132` (`PHAM KHANG BACH`) · **Ko-fi** https://ko-fi.com/khangbachhh

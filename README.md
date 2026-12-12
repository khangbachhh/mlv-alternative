# MLV — Real-Time Key, BPM, Live Chords & MIDI Export

<p align="center">
  <img src="https://img.shields.io/badge/Version-v1.1.1-34d399?style=flat-square" alt="Version v1.1.1" />
  <img src="https://img.shields.io/badge/Download-macOS%20%7C%20Windows-34d399?style=flat-square" alt="Download MLV v1.1.1" />
  <img src="https://img.shields.io/badge/Platform-macOS%20Universal%20%7C%20Windows%20x64%2Fx86%2FARM64-38bdf8?style=flat-square" alt="Platforms" />
  <img src="https://img.shields.io/badge/Price-100%25%20Free%20%C2%B7%20Offline%20C%2B%2B20-ff6b4a?style=flat-square" alt="100% Free" />
</p>

**English** · [Tiếng Việt](#tiếng-việt)

**MLV (`v1.1.1`)** is a lightweight native C++20 desktop analyzer for **macOS** and **Windows** that detects **musical key (Camelot / Major–Minor)**, **rock-solid tempo (BPM)**, **live chord progressions (60 classes including `7`, `maj7`, `m7`)**, **1-click tempo-synced MIDI export (`.mid`)**, **A4 tuning offset (cents)**, **6 compatible harmonic mixes**, and an **84-note spectrum (C1–B7)** in real time or directly from audio files.

It is **100% free**, runs completely offline with zero account, zero cloud upload, zero telemetry, and floats cleanly above any DAW without stealing keyboard or MIDI focus.

<p align="center">
  <a href="https://imbartist.pages.dev/mlv/">
    <img src="https://imbartist.pages.dev/mlv/assets/mlv_showcase_v11.png?v=2" alt="MLV v1.1.1 Studio HUD & Compact Pill" width="880" />
  </a>
</p>

---

## What's New in `v1.1.1`

* **Balanced Major ↔ Minor Key Accuracy (Variant H3):** Fixes relative Major/Minor flips in both directions (`Spot25: 82.7%`, `Compat: 90.7%`, `FullFile: 92.0%` across the 162-track benchmark with `0` regressions) — handling harmonic minor cadences, Aeolian `bVI–bVII–i`, and Pop Major `I–V–vi–IV` / `I–iii–vi–IV` progressions reliably.
* **Live 7th Chord Progression (60 Classes):** Hybrid **NNLS harmonic deconvolution + causal INT8 TCN + Viterbi tracker** detects `Major`, `Minor`, `Dominant 7`, `maj7`, and `m7` chords in real time (`Am9 → Am7 → Fmaj7 → Em7`), highlights active diatonic scale chords, and upgrades triads to 7ths cleanly without false positives.
* **1-Click Tempo-Synced MIDI Export (`Export MIDI`):** Exports clean, voice-led 4-note chord progressions (`.mid`) locked to detected BPM — ready to drag straight into **FL Studio, Ableton Live, or Logic Pro**.
* **Vocal-Safe Tempo Locking & LogCQT Sub-Bass:** Prevents `0.1–0.5 BPM` drift when vocals or synths enter, improves deep sub-bass Key accuracy via LogCQT, and recovers smoothly across breakdown → drop transitions in Spot 32s mode.
* **Outer Quick Quit (`×`) & `BETA TEST KEY` Channel:** Dedicated `×` button (`Cmd+Q` / `Ctrl+Q`) on Compact Pill & Studio HUD, plus opt-in Ed25519 **Beta Test Key** update channel in the Update sheet across macOS Universal & Windows `x64 / x86 / ARM64`.

---

## Why MLV?

| Feature | **MLV `v1.1.1` (Free Desktop App)** | Paid Real-Time Key/BPM Tools | Online Web Chord/BPM Uploaders |
|---|---|---|---|
| **Price & Account** | **100% Free**, no login or paywall | Paid subscription / license | Free tiers with limits / ads |
| **Audio Privacy** | **100% offline local C++20 DSP** | Offline | Must upload audio / wait in queue |
| **Live DAW / System Capture** | macOS 14.2+ per-app/system & Win WASAPI | Yes | No |
| **Compact Pill + Studio HUD** | `580px` pill + 84-note spectrum, **0 DAW focus steal** | Varies | Browser tab only |
| **Batch Offline Analysis** | Drag & drop up to 200 files + **UTF-8 CSV export** | Often separate app | Slow 1-by-1 upload |
| **Live Chords & MIDI Export** | **60-class chords (`7`, `maj7`, `m7`) + 1-click `.mid` export** | No MIDI chord export | Often lacks voice-led 7th MIDI |

---

## Download (`v1.1.1`)

| Platform | Installer / Package (`v1.1.1`) | Notes |
|---|---|---|
| **macOS** *(Apple Silicon + Intel)* | [`MLV_Setup_macOS.pkg`](https://github.com/khangbachhh/mlv-alternative/releases/download/v1.1.1/MLV_Setup_macOS.pkg) | Standard installer to `/Applications` |
| **Windows 64-bit (`x64`)** *(Installer)* | [`MLV_Setup_Windows_x64.exe`](https://github.com/khangbachhh/mlv-alternative/releases/download/v1.1.1/MLV_Setup_Windows_x64.exe) | Per-user install, no Admin rights required |
| **Windows 64-bit (`x64`)** *(Portable)* | [`MLV_Windows_x64_UNSIGNED-DEV.zip`](https://github.com/khangbachhh/mlv-alternative/releases/download/v1.1.1/MLV_Windows_x64_UNSIGNED-DEV.zip) | Extract and run `MLV.exe` directly |
| **Windows 32-bit (`x86`)** *(Installer)* | [`MLV_Setup_Windows_x86.exe`](https://github.com/khangbachhh/mlv-alternative/releases/download/v1.1.1/MLV_Setup_Windows_x86.exe) | 32-bit Windows 7 / 8 / 10 / 11 installer |
| **Windows 32-bit (`x86`)** *(Portable)* | [`MLV_Windows_x86_UNSIGNED-DEV.zip`](https://github.com/khangbachhh/mlv-alternative/releases/download/v1.1.1/MLV_Windows_x86_UNSIGNED-DEV.zip) | Extract and run 32-bit `MLV.exe` directly |
| **Windows ARM64 (`arm64`)** *(Installer)* | [`MLV_Setup_Windows_arm64.exe`](https://github.com/khangbachhh/mlv-alternative/releases/download/v1.1.1/MLV_Setup_Windows_arm64.exe) | Native ARM64 for Snapdragon / ARM PCs |
| **Windows ARM64 (`arm64`)** *(Portable)* | [`MLV_Windows_arm64_UNSIGNED-DEV.zip`](https://github.com/khangbachhh/mlv-alternative/releases/download/v1.1.1/MLV_Windows_arm64_UNSIGNED-DEV.zip) | Extract and run native ARM64 `MLV.exe` |

<details>
<summary>Archived generation 1.0: MLV <code>v1.0.5</code> (macOS &amp; Windows)</summary>

| Platform | Installer / Package (`v1.0.5`) | Notes |
|---|---|---|
| **macOS** *(Apple Silicon + Intel)* | [`MLV_Setup_macOS.pkg`](https://github.com/khangbachhh/mlv-alternative/releases/download/v1.0.5/MLV_Setup_macOS.pkg) | Standard installer to `/Applications` |
| **Windows 64-bit (`x64`)** *(Installer)* | [`MLV_Setup_Windows_x64.exe`](https://github.com/khangbachhh/mlv-alternative/releases/download/v1.0.5/MLV_Setup_Windows_x64.exe) | Per-user install, no Admin rights required |
| **Windows 64-bit (`x64`)** *(Portable)* | [`MLV_Windows_x64_UNSIGNED-DEV.zip`](https://github.com/khangbachhh/mlv-alternative/releases/download/v1.0.5/MLV_Windows_x64_UNSIGNED-DEV.zip) | Extract and run `MLV.exe` directly |
| **Windows 32-bit (`x86`)** *(Installer)* | [`MLV_Setup_Windows_x86.exe`](https://github.com/khangbachhh/mlv-alternative/releases/download/v1.0.5/MLV_Setup_Windows_x86.exe) | 32-bit Windows 7 / 8 / 10 / 11 installer |
| **Windows 32-bit (`x86`)** *(Portable)* | [`MLV_Windows_x86_UNSIGNED-DEV.zip`](https://github.com/khangbachhh/mlv-alternative/releases/download/v1.0.5/MLV_Windows_x86_UNSIGNED-DEV.zip) | Extract and run 32-bit `MLV.exe` directly |
| **Windows ARM64 (`arm64`)** *(Installer)* | [`MLV_Setup_Windows_arm64.exe`](https://github.com/khangbachhh/mlv-alternative/releases/download/v1.0.5/MLV_Setup_Windows_arm64.exe) | Native ARM64 for Snapdragon / ARM PCs |
| **Windows ARM64 (`arm64`)** *(Portable)* | [`MLV_Windows_arm64_UNSIGNED-DEV.zip`](https://github.com/khangbachhh/mlv-alternative/releases/download/v1.0.5/MLV_Windows_arm64_UNSIGNED-DEV.zip) | Extract and run native ARM64 `MLV.exe` |

</details>

### Version History & Release Retention
* **Patch bumps within the same `X.Y` line** (`1.0.0` → `1.0.1`, `1.1.0` → `1.1.1`) keep only the latest patch for that line.
* **Generation lines (`1.0`, `1.1`, `2.1`, ...)** are permanently archived on [GitHub Releases](https://github.com/khangbachhh/mlv-alternative/releases) and **[imbartist.pages.dev/mlv/#lich-su](https://imbartist.pages.dev/mlv/#lich-su)** using each line's latest patch so older generations remain downloadable anytime.

---

## Security, Privacy & Verification

* **Zero network audio & zero tracking:** All DSP, chord inference, and MIDI export run locally in C++20. The only optional network requests are explicit update manifest checks (verified via embedded **Ed25519 signature + SHA-256**) and user-submitted feedback.
* **Verified in-app updates:** Every update downloaded inside MLV is checked against the Ed25519-signed [`deploy/version_1x.json`](deploy/version_1x.json) SHA-256 digest before launch.

| `v1.1.1` Installer | SHA-256 Digest |
|---|---|
| `MLV_Setup_macOS.pkg` | `58cf915a745f5376ec2c594ab810934f32fa3658d2234d8bf7f09409ceb6f0d8` |
| `MLV_Setup_Windows_x64.exe` | `942552c7ab1b30c5fe77f6c1963ba1e137cbbd8fc3603173dfe545ad25a983c0` |
| `MLV_Setup_Windows_x86.exe` | `afbfd052070c963ebcb36af4c7e72c46bd30793c6f3fa68892ef39e41bc6a1c1` |
| `MLV_Setup_Windows_arm64.exe` | `4256a9b009fcc9666a27365dfef6efeaaf574f6cf70585d5b9ab221ecf7b4944` |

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
* **Live Chord Progression & MIDI Export:** tracks up to 60 chord classes (including `7`, `maj7`, `m7`) with diatonic `SCALE` highlights; click any chord pill to copy, click **Copy Chords**, or click **Export MIDI** for a tempo-synced `.mid` file (4-note studio voicings for 7ths).
* **Offline File Analysis & CSV Export:** drag & drop or click **Open File** (`Cmd+O` / `Ctrl+O`) for **WAV, MP3, FLAC, AIFF, M4A**; keeps up to **200 tracks** and exports UTF-8 via **Export CSV** (`Cmd+S` / `Ctrl+S`).
* **One-Click Copy & Memory:** click **Key**, **BPM**, or any of the **6 compatible harmonic tiles** to copy; switch `Sharps / Flats / Camelot`; halve/double BPM (`÷2`, `×2`); pin above DAW; collapse to **Compact Pill** (`Cmd+E` / `Ctrl+E`); quit anytime via **`×`** (`Cmd+Q` / `Ctrl+Q`). Preferences auto-save cleanly.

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

<p align="center">
  <a href="https://imbartist.pages.dev/mlv/?lang=vi">
    <img src="https://imbartist.pages.dev/mlv/assets/mlv_showcase_v11_vi.png?v=1" alt="Giao diện Studio HUD và Thanh thu gọn MLV v1.1.1" width="880" />
  </a>
</p>

**MLV (`v1.1.1`)** là ứng dụng desktop C++20 gọn nhẹ cho **macOS** và **Windows**, nhận diện **tông nhạc (Camelot / Major–Minor)**, **BPM**, **vòng hợp âm thời gian thực 60 lớp (gồm cả `7 / maj7 / m7`)**, **xuất thẳng file MIDI chuẩn tempo (1-Click Export MIDI)**, **độ lệch A4 (cents)**, **6 gợi ý hòa âm** và **phổ 84 nốt (C1–B7)** theo thời gian thực hoặc kéo thả file **WAV, MP3, FLAC, AIFF, M4A** (lưu 200 bài, xuất CSV UTF-8), **miễn phí 100%** và ghim nổi không cướp focus DAW.

* **Điểm mới chính thức trên `v1.1.1`:**
  * **Cân bằng nhận diện Key Trưởng ↔ Thứ hai chiều (Variant H3):** Sửa lỗi đo nhầm giữa giọng Trưởng và Thứ tương đối (`Spot25: 82.7%` / `Compat: 90.7%` trên 162 track test với `0` hồi quy), xử lý ổn định cả vòng `bVI–bVII–i`, Harmonic Minor lẫn Pop Major `I–V–vi–IV` / `I–iii–vi–IV`.
  * **Live Chord Progression (60 lớp, gồm cả hợp âm `7 / maj7 / m7`):** Kết hợp **NNLS + AI INT8 TCN + Viterbi** bắt hợp âm mượt, đầy đủ và tô sáng hợp âm nằm trong scale.
  * **Xuất file MIDI theo tempo (1-Click Export MIDI):** Bấm là xuất ngay file `.mid` xếp sẵn voicing 4 nốt kéo thẳng vào **FL Studio / Ableton / Logic**.
  * **Khóa Tempo chống lệch Vocal & LogCQT Sub-Bass:** Hết nhảy `0.1–0.5 BPM` khi vocal/nhạc cụ vào, bắt Key sub-bass sâu & phục hồi mượt qua breakdown → drop.
  * **Nút tắt nhanh `×` & kênh `BETA TEST KEY`:** Có nút `×` bên ngoài (`Cmd+Q` / `Ctrl+Q`) và hỗ trợ mã thử nghiệm Beta ký số Ed25519 ngay trong hộp thoại Cập nhật.
* **Tải xuống `v1.1.1`:** **v1.1.1** đã phát hành chính thức tại [imbartist.pages.dev/mlv/vi/](https://imbartist.pages.dev/mlv/vi/) · [GitHub Releases](https://github.com/khangbachhh/mlv-alternative/releases/tag/v1.1.1) *(nhánh cũ `v1.0.5` vẫn được lưu vĩnh viễn tại mục [Lịch sử phiên bản](https://imbartist.pages.dev/mlv/vi/#lich-su))*.
* **Tương thích:** macOS `14.2+` thu toàn hệ thống / từng app không cần driver ảo (`13.0–14.1` dùng offline & Input/BlackHole; chạy native cả Apple Silicon & Intel); Windows `7/8/8.1/10/11` cho cả `x64` (64-bit), `x86` (32-bit) và `ARM64` native, độc lập không cần `.NET`/`VC++` *(Windows N/KN đọc MP3/FLAC/M4A cần Media Feature Pack)*. Hộp thoại **Góp ý / Báo lỗi** có sẵn ngay trong cả app macOS và Windows.
* **Ủng hộ tác giả (tự nguyện):** **MoMo / VietQR** `PSP2633711500000132` (`PHAM KHANG BACH`) · **Ko-fi** https://ko-fi.com/khangbachhh

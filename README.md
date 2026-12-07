# MLV — Real-Time Key, BPM & Note Spectrum Analyzer

**English** · [Tiếng Việt](#tiếng-việt)

**MLV** (`v1.0.5`) is a lightweight desktop analyzer for **macOS** and **Windows** that detects **musical key (Camelot / Major–Minor)**, **tempo (BPM)**, **A4 tuning offset (cents)**, **6 compatible harmonic mixes**, and an **84-note spectrum (C1–B7)** in real time or directly from audio files.

It is **100% free**, works out of the box with no account or feature gates, and floats cleanly above any DAW without stealing keyboard or MIDI focus.

---

## Download (`v1.0.5`)

* **What's new in `v1.0.5`:** added an outer **Quick Quit (`×`)** button with anti-misclick divider and Crimson Rose hover glow on both Compact Pill (`580px`) and Expanded Studio HUD (`Cmd+Q` / `Ctrl+Q` on macOS & Windows), alongside upgraded Spot Mode Key & Tempo accuracy (sawtooth bass 5th-harmonic suppression, Aeolian `+1 Fifth` rescue, balanced half-split guard, and coherent-window + bar-periodicity BPM tracking).

Download the latest release from the official website **[imbartist.pages.dev/mlv](https://imbartist.pages.dev/mlv)** or directly from [GitHub Releases](https://github.com/khangbachhh/mlv-alternative/releases/latest):

| Platform | Installer / Package | Notes |
|---|---|---|
| **macOS** *(Apple Silicon + Intel)* | `MLV_Setup_macOS.pkg` | Standard installer to `/Applications` |
| **Windows 64-bit (`x64`)** *(Installer)* | `MLV_Setup_Windows_x64.exe` | Per-user install, no Admin rights required |
| **Windows 64-bit (`x64`)** *(Portable)* | `MLV_Windows_x64_UNSIGNED-DEV.zip` | Extract and run `MLV.exe` directly |
| **Windows 32-bit (`x86`)** *(Installer)* | `MLV_Setup_Windows_x86.exe` | 32-bit Windows 7 / 8 / 10 / 11 installer |
| **Windows 32-bit (`x86`)** *(Portable)* | `MLV_Windows_x86_UNSIGNED-DEV.zip` | Extract and run 32-bit `MLV.exe` directly |
| **Windows ARM64 (`arm64`)** *(Installer)* | `MLV_Setup_Windows_arm64.exe` | Native ARM64 for Snapdragon / ARM PCs |
| **Windows ARM64 (`arm64`)** *(Portable)* | `MLV_Windows_arm64_UNSIGNED-DEV.zip` | Extract and run native ARM64 `MLV.exe` |

### Version History & Previous Releases
* **Patch bumps within the same `X.Y` line** (`1.0.0` → `1.0.1`, `1.1.0` → `1.1.1`) keep only the latest patch for that line.
* **Generation lines (`1.0`, `1.1`, `2.1`, ...)** are permanently archived on [GitHub Releases](https://github.com/khangbachhh/mlv-alternative/releases) and **[imbartist.pages.dev/mlv/#lich-su](https://imbartist.pages.dev/mlv/#lich-su)** using each line's latest patch so older generations remain downloadable anytime.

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

[Back to English](#mlv--real-time-key-bpm--note-spectrum-analyzer)

**MLV** (`v1.0.5`) là ứng dụng desktop gọn nhẹ cho **macOS** và **Windows**, nhận diện **tông nhạc (Camelot / Major–Minor)**, **BPM**, **độ lệch A4 (cents)**, **6 gợi ý hòa âm** và **phổ 84 nốt (C1–B7)** theo thời gian thực hoặc kéo thả file **WAV, MP3, FLAC, AIFF, M4A** (lưu 200 bài, xuất CSV UTF-8), **miễn phí 100%** và ghim nổi không cướp focus DAW. *(Bản `v1.0.5` bổ sung nút tắt nhanh `×` bên ngoài ở cả Thanh thu gọn & Studio HUD cùng nâng cấp thuật toán đo Key & BPM Spot 32s.)*

* **Trang tải chính thức:** [imbartist.pages.dev/mlv](https://imbartist.pages.dev/mlv) · [GitHub Releases](https://github.com/khangbachhh/mlv-alternative/releases/latest) · [Lịch sử bản cũ](https://imbartist.pages.dev/mlv/#lich-su) *(mỗi nhánh `1.0`, `1.1`, `2.1`… được lưu vĩnh viễn theo bản vá `.Z` mới nhất của nhánh đó)*
* **Tương thích:** macOS `14.2+` thu toàn hệ thống / từng app không cần driver ảo (`13.0–14.1` dùng offline & Input/BlackHole; chạy native cả Apple Silicon & Intel); Windows `7/8/8.1/10/11` cho cả `x64` (64-bit), `x86` (32-bit) và `ARM64` native, độc lập không cần `.NET`/`VC++` *(Windows N/KN đọc MP3/FLAC/M4A cần Media Feature Pack)*. Hộp thoại **Góp ý / Báo lỗi** có sẵn ngay trong cả app macOS và Windows.
* **Cài đặt nhanh:** macOS mở `MLV_Setup_macOS.pkg` (nếu chặn lần đầu: chuột phải `MLV.app` → **Open** hoặc **Privacy & Security → Open Anyway**); Windows chọn `MLV_Setup_Windows_x64.exe` / `x86.exe` / `arm64.exe` hoặc giải nén `.zip` (nếu hiện SmartScreen: **More info → Run anyway**).
* **Ủng hộ tác giả (tự nguyện):** **MoMo / VietQR** `PSP2633711500000132` (`PHAM KHANG BACH`) · **Ko-fi** https://ko-fi.com/khangbachhh

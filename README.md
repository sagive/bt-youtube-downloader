<div align="center">

<img src="assets/icon.png" alt="BT YouTube Downloader Logo" width="120" />

# 🎬 BT YouTube Downloader

![Python Version](https://img.shields.io/badge/python-3.10%2B-blue?style=for-the-badge&logo=python&logoColor=white)
![CustomTkinter](https://img.shields.io/badge/GUI-CustomTkinter-blueviolet?style=for-the-badge)
![Engine](https://img.shields.io/badge/Engine-yt--dlp-red?style=for-the-badge&logo=youtube)
![FFmpeg](https://img.shields.io/badge/Encoder-FFmpeg-green?style=for-the-badge&logo=ffmpeg&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey?style=for-the-badge)
[![Release](https://img.shields.io/badge/Release-v1.0.9-orange?style=for-the-badge)](https://github.com/sagive/bt-youtube-downloader/releases/latest)
[![Download from SourceForge](https://img.shields.io/badge/Download-SourceForge-orange?style=for-the-badge&logo=sourceforge)](https://sourceforge.net/projects/bt-youtube-downloader/files/latest/download)
[![Available on itch.io](https://img.shields.io/badge/Available_on-itch.io-fa5c5c?style=for-the-badge&logo=itch.io)](https://sagive.itch.io/bt-youtube-downloader)

<br/>

**A modern, fast, and feature-rich desktop YouTube video and audio downloader built with Python, CustomTkinter, and `yt-dlp`.** *An open-source project for educational purposes.*

</div>

---

## 🖼️ Application Preview

<div align="center">
  <img src="assets/screenshot.png" alt="BT YouTube Downloader Interface" width="850" />
</div>

---

## ✨ Features & Highlights

### 🎥 High Quality Video & Audio Downloads
- **Up to 4K / 2160p 60fps**: Download videos at their highest available native quality (4K, 1440p, 1080p, 720p, 480p, 360p).
- **High-Bitrate Audio Extraction**: Extract audio directly to MP3 or M4A with 192k/320k sound fidelity.
- **Smart Stream Muxing**: Automatically merges optimal separate video and audio streams using FFmpeg.

### 🐦 Twitter / X & Social Media Compatibility Mode
- Includes a dedicated post-processor (`TwitterCompatibilityPP`) ensuring downloaded files conform strictly to Twitter/X, Instagram, and web video standards:
  - **Video Codec**: H.264 (AVC) Baseline/High Profile
  - **Pixel Format**: YUV420p (8-bit)
  - **Audio Codec**: AAC / MP3
  - **Faststart Enabled**: Relocates `moov` atom to the beginning of the file for instant streaming playback.

### 🌐 Multi-Language Support (i18n)
- Seamless real-time language switching:
  - 🇺🇸 **English**
  - 🇮🇱 **עברית (Hebrew)** — Full RTL alignment and Hebrew strings
  - 🇮🇳 **हिंदी (Hindi)**
  - 🇹🇭 **ภาษาไทย (Thai)**

### 🎨 Modern Dark & Light Mode UI
- Built with **CustomTkinter** for crisp DPI scaling and macOS/Windows 11 modern aesthetics.
- Quick toggle between **Dark**, **Light**, and **System** themes.
- Animated progress bars, real-time download speeds (MB/s), file size estimation, and ETA timers.

### 📋 Download Queue & History Tracker
- Visual history of downloaded items saved locally in `recent_downloads.json`.
- **▶ Watch**: Direct button to launch the video in your default browser.
- **📂 Open Folder**: One-click jump to the local directory containing the downloaded file.
- Option to clear history anytime.

### ⚙️ Advanced Capabilities
- **Subtitles Download**: Embed or download subtitles in English, Hebrew, Spanish, French, German, and more.
- **Playlist Batch Download**: Detects and downloads complete YouTube playlists automatically.
- **Custom Filename Templates**: Flexible naming rules (e.g., `%(title)s.%(ext)s`, `%(channel)s - %(title)s.%(ext)s`).
- **Auto-Install FFmpeg**: One-click automated download and setup of FFmpeg binaries if not detected on the host system.

---

## 📝 Changelog

- **v1.0.9**: Enabled remote EJS JS challenge solver with Node.js runtime to resolve `Requested format is not available` errors.
- **v1.0.8**: Added YouTube Cookies support (browser & `cookies.txt`) with an in-app guide link, upgraded `yt-dlp`, and improved bot-check error handling.
- **v1.0.7**: Fixed Twitter/X codec compatibility by prioritizing H.264 streams and auto-re-encoding AV1/VP9 videos via `TwitterCompatibilityPP`.
- **v1.0.6**: Added Square/Sharp UI corner style option, vibrant Dark/Light palettes, circular Settings button, and rounded ETA display.
- **v1.0.5**: Fixed available video quality detection (1080p/4K) by removing restricted `player_client` extractor arguments.
- **v1.0.4**: Added dedicated Subtitles tab with font size and margin options, and stripped duplicate streams in Hardsub mode.
- **v1.0.2 – v1.0.3**: Added Hardsub subtitle burning, Shorts vertical resolution detection, and bundled `curl_cffi`.
- **v1.0.0 – v1.0.1**: Initial public release with CustomTkinter UI, multi-language support, FFmpeg muxing, and download history.

---

## 📋 System Requirements

- **Operating System**: Windows 10/11, macOS 11+, or Linux
- **Python**: Python 3.10 or higher
- **FFmpeg**: Required for high-resolution (1080p+) video muxing and audio conversions (can be auto-installed via the app).

---

## 🚀 Installation & Quick Start

### 1. Clone the Repository
```bash
git clone https://github.com/sagive/bt-youtube-downloader.git
cd bt-youtube-downloader
```

### 2. Create and Activate a Virtual Environment
```bash
# Windows (PowerShell / CMD)
python -m venv .venv
.venv\Scripts\activate

# Linux / macOS
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Run the Application
```bash
python youtube_downloader.py
```

---

## 🛠️ Building a Standalone Executable (.exe)

You can package the entire application into a standalone executable using the included PyInstaller specification file:

```bash
# Install PyInstaller
pip install pyinstaller

# Build the executable
pyinstaller "YouTube Downloader.spec"
```

The compiled standalone executable will be located in the `dist/` directory.

---

<a id="youtube-cookies-guide"></a>
## 🔐 Fixing "Sign in to confirm you're not a bot" (YouTube Cookies Guide)

Sometimes YouTube flags requests with:  
`Sign in to confirm you're not a bot. Use --cookies-from-browser or --cookies for the authentication.`

> **Why not a built-in "Sign in with Google" button?**  
> Google blocks embedded desktop WebView logins (`disallowed_useragent` / *"This browser or app may not be secure"*), and `yt-dlp` does not support direct username/password login. Using browser cookies is the official and secure way to authenticate.

You can solve this in **2 ways** via **Settings (⚙) → YouTube Cookies**:

> [!IMPORTANT]
> **Why does an exported `cookies.txt` stop working after a day?**  
> Google & YouTube rotate session security tokens (`__Secure-1PSIDTS` / `__Secure-3PSIDTS`) every few hours while you keep browsing in your main Chrome/Edge profile, which invalidates previously exported files.  
> **To avoid re-exporting every day, use one of the two permanent methods below:**
> 1. **Zero-Maintenance (Recommended) — Use Firefox:** Sign in to YouTube once in **Firefox** and select **`Browser: Firefox`** in Settings. Firefox does not lock or DPAPI-encrypt its cookies on Windows, so the app always reads fresh, live cookies automatically.
> 2. **Long-Lasting `cookies.txt` — Export from Incognito:** Open a **Chrome Incognito** window (enable the extension in Incognito), sign in to **[youtube.com](https://www.youtube.com)**, export `cookies.txt`, and **immediately close the Incognito window** (do *not* click Sign Out). Because that session is no longer active in Chrome, its tokens will not rotate and the file stays valid long-term.

### Option 1: Use Firefox Directly (Best & Zero Maintenance)
Firefox does not lock or DPAPI-encrypt its cookies on Windows:
1. Open **Firefox** and sign in to **[youtube.com](https://www.youtube.com)**.
2. In **BT YouTube Downloader**, open **Settings (⚙)** → **YouTube Cookies** → choose **`Browser: Firefox`**.

### Option 2: Export `cookies.txt` (For Chrome / Edge / Brave)
On Windows, Chrome and Edge lock their cookie database while running and use DPAPI encryption. Exporting a `cookies.txt` file works reliably even while your browser stays open:
1. Install an open-source cookie exporter extension in Chrome/Edge, such as **[Get cookies.txt LOCALLY](https://chromewebstore.google.com/detail/get-cookies-txt-locally/cclelndahbckbenkjhflpdbgdldlbecc)** *(tip: enable it in Incognito if you want a long-lasting export)*.
2. Go to **[youtube.com](https://www.youtube.com)** (preferably in a fresh **Incognito** window) and make sure you are signed in.
3. Click the extension icon while on `youtube.com` → **Export** (Netscape format) and save the file as `cookies.txt` somewhere safe (e.g. `Documents\cookies.txt`).
4. If you exported from Incognito, **close the Incognito window immediately** without signing out.
5. In **BT YouTube Downloader**, open **Settings (⚙)** → **YouTube Cookies** → choose **`cookies.txt File`** → click **Browse...** and select your `cookies.txt`.

> **Tip:** Keep your `cookies.txt` file private — it contains your active YouTube session. Never share or commit it to Git.

---

## 📁 Project Structure

```
bt-youtube-downloader/
├── assets/
│   ├── icon.png                # High-res application icon (512x512)
│   ├── screenshot.png          # App preview screenshot
│   └── bt-ytdownloader-v1000.png # Release banner / badge graphic
├── requirements.txt            # Python package dependencies
├── youtube_downloader.py       # Main application & GUI source code
├── YouTube Downloader.spec     # PyInstaller build specification
├── LICENSE                     # MIT open-source license
├── .gitignore                  # Git ignore definitions
└── README.md                   # Project documentation
```

---

## 🧩 Dependencies & Libraries

- [`yt-dlp`](https://github.com/yt-dlp/yt-dlp) — Powerful YouTube & streaming extraction engine.
- [`customtkinter`](https://github.com/TomSchimansky/CustomTkinter) — Modern UI extension library for Tkinter.
- [`Pillow`](https://python-pillow.org/) — Image loading and thumbnail rendering.

---

## 👨‍💻 Author & Credits

Developed independently by **Sagive**, Senior Developer and Technical Specialist at [BrandTactics](https://brandtactics.co.il/). Created as an open-source productivity utility for content creators, video editors, and digital marketing teams.

- **SourceForge Project**: [https://sourceforge.net/projects/bt-youtube-downloader/](https://sourceforge.net/projects/bt-youtube-downloader/)
- **itch.io Project**: [https://sagive.itch.io/bt-youtube-downloader](https://sagive.itch.io/bt-youtube-downloader)
- **GitHub Repository**: [https://github.com/sagive/bt-youtube-downloader](https://github.com/sagive/bt-youtube-downloader)

---

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

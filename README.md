# ⬇️ TikTok & Instagram Downloader (Web)

Paste a link, get the video. **TikTok downloads without watermark in HD**, plus an audio-only (MP3) option. Instagram is supported on a best-effort basis. Everything runs from a single HTML file in the browser.

![License](https://img.shields.io/badge/license-MIT-brightgreen)
![No build](https://img.shields.io/badge/build-none-blue)

## 🔴 Live Demo

**[Open the live demo →](https://premology.github.io/tiktok-instagram-downloader/)**

## ✨ Features

- **TikTok** — no-watermark HD & SD video, watermark version, and MP3 audio, with cover, title, and author preview + inline player
- **Instagram** — posts & reels via the public cobalt API (best effort — Meta changes its defenses often)
- Automatic fallback between two download engines for TikTok
- No server, no signup, no ads — one `index.html`

## 🛠️ How it works

- TikTok links are resolved by the free [tikwm](https://tikwm.com) API, which returns the original (unwatermarked) stream URLs.
- Instagram (and TikTok fallback) goes through the public [cobalt](https://github.com/imputnet/cobalt) API.
- Because both are third-party public APIs, availability can vary — the page tells you honestly when a fetch fails instead of faking success.

## ⚖️ Fair use

Only download content you own or have permission to reuse, and always credit creators.

## 📄 License

MIT — fork it, host it, make it yours. A star ⭐ is appreciated!

# tSaver – Media Downloader

tSaver is a desktop app for Windows that makes it easy to download videos and audio from YouTube, Facebook, Instagram, TikTok, and **1800+** other websites.

> This GitHub repository is used **only for hosting installers and auto‑update metadata**.  
> The application source code is kept in a private repository.

## Download

- Official website: [https://tsaver.net](https://tsaver.net)
- Latest Windows installer: check the **Releases** section of this repo.

## Features

- Download from 1800+ websites
- Multiple quality options (4K, 1080p, 720p, etc.)
- Playlist & channel downloads
- Audio extraction (MP3, M4A, OPUS)
- Subtitle download with multi‑language support
- Download history & playlist management
- Clean, modern user interface

## Auto Updates

tSaver uses **electron‑updater** with GitHub Releases:

- The app checks for updates against the **latest published release** in this repo.
- Installers (`.exe`) and `latest.yml` are uploaded automatically by the build pipeline.

To update:

1. Publish a new GitHub release (e.g. `v1.0.2`) with the generated assets.
2. Users can then use **Settings → About → Check for Updates** inside the app.

## Support

- Website: [https://tsaver.net](https://tsaver.net)
- Support: [https://tsaver.net/support](https://tsaver.net/support)

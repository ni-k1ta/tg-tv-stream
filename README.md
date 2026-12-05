# Telecast

![Android 8.0+](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)
![Android TV](https://img.shields.io/badge/Android%20TV-supported-3DDC84?logo=androidtv&logoColor=white)
![Chromecast](https://img.shields.io/badge/Chromecast-supported-4285F4?logo=googlecast&logoColor=white)
[![Release](https://img.shields.io/github/v/release/ni-k1ta/tg-tv-stream)](https://github.com/ni-k1ta/tg-tv-stream/releases/latest)
[![License: freeware](https://img.shields.io/badge/License-freeware-blue.svg)](LICENSE)

Watch videos from Telegram on your TV, without copying them to a flash drive and without waiting for the download. Pick videos from your chats on the phone, and the TV starts playing while the video is still being downloaded. A long video split into several parts plays as one queue.

No always-on server is needed: the phone is the server while you watch.

<p>
  <img src="screenshots/phone/home_playing_dark.png" width="200" alt="Phone: now playing and queue">
  <img src="screenshots/phone/pick_videos_light.png" width="200" alt="Phone: picking videos in a chat">
  <img src="screenshots/phone/devices_dark.png" width="200" alt="Phone: choosing where to watch">
</p>
<p>
  <img src="screenshots/tv/tv_waiting.png" width="410" alt="TV: waiting screen">
  <img src="screenshots/tv/tv_player_controls.png" width="410" alt="TV: player controls">
</p>

[![Google Play: coming soon](https://img.shields.io/badge/Google_Play-coming_soon-lightgrey?style=for-the-badge&logo=googleplay&logoColor=white)](#)
[![RuStore: coming soon](https://img.shields.io/badge/RuStore-coming_soon-lightgrey?style=for-the-badge)](#)
[![Download APK from GitHub](https://img.shields.io/badge/GitHub-download_APK-2AABEE?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ni-k1ta/tg-tv-stream/releases/latest)

## How it works

```mermaid
flowchart LR
    TG["Telegram"] --> P["Telecast<br/>on the phone"]
    P -- "home Wi-Fi" --> TV["Telecast<br/>on Android TV"]
    P -. "or" .-> CC["Chromecast"]
```

The phone signs in to Telegram and streams the video to the TV over your home Wi-Fi. Install the TV app on an Android TV, or send videos to a Chromecast without installing anything on the TV.

## Features

- Pick videos from any of your Telegram chats, with search, covers, duration and size. Videos sent as files (`.mkv`) work too.
- Playback starts after the first megabytes; seeking works while the video is still downloading.
- A video split into parts (`part1`, `2 of 3`, `S01E05`) is recognized, and all its parts can be added at once.
- A queue with a remote control on the phone: play / pause, previous / next, jump to any video. The queue survives restarts.
- A TV player made for a remote. A broken file is skipped instead of stopping the queue.
- The TV is found on the network automatically. Light and dark theme, English and Russian interface.
- Share a video to *Telecast* from any app.

## Installation

Download both APKs from the [latest release](https://github.com/ni-k1ta/tg-tv-stream/releases/latest):

- `telecast-phone.apk` for the phone,
- `telecast-tv.apk` for the Android TV (not needed for Chromecast).

On the TV, the APK can be installed with a file manager from a flash drive, or over the network with `adb`:

```sh
adb connect <tv-ip>:5555
adb -s <tv-ip>:5555 install -r telecast-tv.apk
```

Requires Android 8.0 or newer on both devices. The phone and the TV must be on the same network.

## Privacy and security

- Your Telegram session stays on the phone. Telecast has no servers of its own and collects nothing.
- Video and commands go over plain HTTP inside your local network, so use it on a trusted home network.

Full text: [privacy policy](https://ni-k1ta.github.io/telecast/privacy/).

## Support

Telecast is free. If it made your evenings a little easier, you can support the author: [ni-k1ta.github.io/support](https://ni-k1ta.github.io/support/).

## License

Telecast is free to download and use: [ni-k1ta Freeware License](LICENSE). Publishing the app anywhere else, or changed versions of it, needs written permission from the author.

Third-party components are listed in [licenses](licenses/README.md).

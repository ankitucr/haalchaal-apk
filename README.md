<div align="center">

# 💬 Haal Chaal — Premium Secure Messaging

**Fast, private messaging, HD voice & video calling, and 24-hour status updates — built for everyday Indian networks.**

[![Latest Release](https://img.shields.io/github/v/release/ankitucr/haalchaal-apk?label=Latest%20Release&color=00A884&style=for-the-badge)](https://github.com/ankitucr/haalchaal-apk/releases/latest)
[![Platform](https://img.shields.io/badge/Android-8.0%2B%20(arm64--v8a)-0A84FF?style=for-the-badge&logo=android&logoColor=white)](https://github.com/ankitucr/haalchaal-apk/releases)
[![Downloads](https://img.shields.io/github/downloads/ankitucr/haalchaal-apk/total?color=25D366&style=for-the-badge)](https://github.com/ankitucr/haalchaal-apk/releases)

<!-- AUTO_SYNC_NAV_START -->
**[📥 Download v1.0.12 APK](https://github.com/ankitucr/haalchaal-apk/releases/latest)** · **[✨ Features](#-key-features)** · **[🆕 What's New](#-whats-new)** · **[📲 Install Guide](#-download--installation)**
<!-- AUTO_SYNC_NAV_END -->

</div>

---

## 🌟 About Haal Chaal

**Haal Chaal** is a lightweight, offline-first Android messaging and calling app engineered for smooth performance across **5G, 4G, 3G, and Wi-Fi**. It pairs real-time messaging and WebRTC HD calling with an adaptive Light & Deep Obsidian Dark interface.

---

## ✨ Key Features

### 💬 Real-Time Messaging
- **Instant Sync & Offline Outbox:** Real-time Socket.IO messaging with delta-sync on reconnect and a persistent FIFO offline queue (zero lost or duplicate messages).
- **Live Receipts & Presence:** Online status, last seen, typing/recording indicators, and delivery/read ticks (including background double-tick delivery when the app is closed).
- **Full Chat Controls:** Swipe-to-Reply with media thumbnails, Emoji Reactions, Starred & Pinned messages, 15-minute Edit, Delete for Me / Everyone, Multi-Chat Forward, Disappearing Messages (`24h / 7d / 90d`), In-Chat Search, Drafts, Pin, Mute, and Archive.
- **Smooth Chat Experience:** Borderless auto-expanding input bar, seamless Emoji ↔ Keyboard toggle, and fluid send/receive bubble animations.

---

### 📞 HD Voice & Video Calling
- **1-to-1 Voice & Video Calls:** Powered by Unified-Plan WebRTC + Coturn relay with seamless mid-call **Voice → Video upgrade**.
- **Thermal-Cool 24fps Adaptive Engine:** Automatically adjusts video quality (`HD+ / HD / SD / Lite`) silently in the background to keep phones cool on long calls while protecting clear Opus FEC voice.
- **Real-Time Portrait Face Glow:** 1-tap GPU lighting presets (`Natural`, `Studio`, `Warm`, `Off`) for clearer faces in low light.
- **Network Handover & Recovery:** 20-second call reconnect grace period, glare-free ICE restarts across Wi-Fi ↔ 5G/4G switches, media-stall recovery, and Android Low-Latency Wi-Fi Lock.
- **Native Call Ergonomics:** Bluetooth/headset-safe audio routing (Android 12–16), hardware ear-proximity screen-off during voice calls, lockscreen incoming UI with pre-answer Mute/Camera toggles, floating mini-call overlay, and saved phonebook caller names.

---

### 🖼️ Rich Media, Editor & Offline Cache
- **Built-In Media Editor:** Crop (`Free`, `1:1`, `4:3`, `16:9`), rotate, freehand draw/mark with undo, draggable text overlays, video clip trimmer, document rename, captions, and **View Once** mode.
- **Hybrid Camera & Media Albums:** Tap for photo or hold for video (up to 60s), flash, camera flip, recent gallery strip, and multi-select sharing (up to 20 items) auto-grouped into clean media grids.
- **Full-Screen Media Viewer:** Hero animations, pinch/double-tap zoom, swipe-down dismiss, inline Reply, quick reactions, Star, Forward, and **Save to Gallery**.
- **0ms Local Disk Cache:** Permanent local storage for avatars and attachments plus Android Gallery sync (`Pictures/Haal Chaal` & `Movies/Haal Chaal`).
- **All Attachments Supported:** Voice notes with interactive waveform & `1x / 1.5x / 2x` speed, Documents (native open), Location cards with Map & Directions, Contact cards, and interactive live Polls.

---

### ⭕ 24-Hour Status / Stories
- **Photos, Videos & Styled Text:** Share camera/gallery media with captions or custom text statuses (10 gradient themes, 5 font styles, adjustable text size).
- **Live Segmented Status Rings:** Unseen **Green** and viewed **Grey** rings synced across Updates, Chats, and ChatRoom headers — tap any ringed avatar to choose **View status** or **View profile photo**.
- **Full-Screen Story Viewer:** Hold-to-pause, swipe-down dismiss, cross-contact playback, reactions, direct replies, forwarding, privacy controls, and live **Viewed by** list.

---

### 🔔 Smart Notifications & 📤 System Share
- **Rich Chat Notifications:** Displays your saved contact name, circular contact DP, monochrome `HA` status bar icon, and stacked message previews.
- **Inline Reply & Mark as Read:** Reply directly from the notification shade in foreground, background, or killed states via a 3-tier delivery fallback with automatic JWT token refresh.
- **Missed Call Alerts:** Dedicated Missed Voice & Video Call notifications with **Call back** and **Message** quick actions.
- **Android System Share Sheet:** Share photos, videos, documents, audio, links, or text directly to Haal Chaal from Gallery, Chrome, YouTube, Files, or any other app.

---

### 🎨 Personalization & Privacy
- **Adaptive Light & Dark Theme:** Follows your system theme across every screen with balanced typography and purposeful haptics.
- **Custom Photo Wallpapers:** Pick any Gallery photo as a chat wallpaper, fine-tune readability with a live **Wallpaper Dimming** slider, and apply per-chat or globally alongside built-in presets.
- **Security & Controls:** Encrypted token storage, refresh-token session management, biometric lock support, block/report tools, media cache storage manager, and call-only lockscreen wake.

---

## 🆕 What's New

<!-- AUTO_SYNC_WHATS_NEW_START -->
> **Latest Release:** [`v1.0.12`](https://github.com/ankitucr/haalchaal-apk/releases/latest) — *Direct Video Call Fix, 3-Tier Notification Reply & Navigation Stability*

### 📞 Voice & Video Calling Fixes
- **Direct Video Call Crash Fixed (Android 10–16):** Stabilized `RTCVideoView` SurfaceTexture layers during Calling → Connected PiP transitions, enforced Unified-Plan `onTrack`-only video binding, and added clean JNI callback teardown to eliminate hard crashes on direct video calls.
- **Android 12–16 AudioManager & Bluetooth Stability:** Consolidated call audio routing through native `setCommunicationDevice` + AudioFocus and prevented mid-call UI sound taps from resetting Bluetooth SCO or speakerphone.
- **Voice Call & Mid-Call Video Upgrade Reliability:** Verified ear-proximity screen-off, Bluetooth/earpiece route switching, thermal-cool 24fps video mode, and saved phonebook caller names across incoming and outgoing calls.

### 🔔 Notifications & Navigation Upgrades
- **3-Tier Notification Inline Reply + R8 Protection:** Rebuilt direct notification reply with Live Socket → Authenticated REST (with automatic JWT refresh) → Transient Background Socket.IO fallback and ProGuard keep rules so replies deliver reliably in foreground, background, and killed states.
- **Notification Back-Button White Screen Fixed:** Opening a chat from a notification and pressing Back now cleanly returns to the **Chats** screen instead of a blank white screen.
- **Missed Voice & Video Call Notifications:** Added dedicated missed-call alerts displaying the caller's saved contact name, circular profile photo, stacked missed count, and quick **Call back** / **Message** buttons.

*[View full release notes on GitHub →](https://github.com/ankitucr/haalchaal-apk/releases/latest)*
<!-- AUTO_SYNC_WHATS_NEW_END -->

---

## 📲 Download & Installation

<!-- AUTO_SYNC_INSTALL_START -->
1. Open the **[Latest Release (`v1.0.12`)](https://github.com/ankitucr/haalchaal-apk/releases/latest)** page.
2. Download **[`haalchaal-v1.0.12.apk`](https://github.com/ankitucr/haalchaal-apk/releases/latest)** (`arm64-v8a`).
3. Tap the downloaded APK on your Android phone *(allow **Install unknown apps** if prompted)*.
4. Tap **Install / Update** — your existing chats, wallpapers, and login session stay intact.
<!-- AUTO_SYNC_INSTALL_END -->

---

## 📋 Requirements

| Item | Details |
| :--- | :--- |
| **Android** | Android 8.0 (API 26) or higher — tested up to Android 16 |
| **ABI** | `arm64-v8a` |
| **Permissions** | Notifications, Contacts, Microphone, Camera, Photos/Media, and optional Location |

---

<div align="center">

*Designed & built with ❤️ in India by **[Ankit Shrivastav](https://github.com/ankitucr)**.*

</div>

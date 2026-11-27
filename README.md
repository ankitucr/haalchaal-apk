
💬 Haal Chaal — Premium Secure Messaging
Fast, private, and fluid messaging, HD calling, and status updates — built for everyday Indian networks.
� � �
📥 Download v1.0.11 APK • ✨ Features • 🆕 What's New in v1.0.11 • 📲 Installation

🌟 Overview
Haal Chaal is a modern Android messaging and calling application crafted for speed, visual clarity, and reliability across 5G, 4G, 3G, and Wi-Fi networks. It combines an offline-first real-time messaging engine, low-latency WebRTC voice & video calling, 24-hour status updates, native Android Share Sheet integration, and an adaptive Light & Dark interface.
✨ Full Feature Breakdown
💬 Real-Time Messaging & Offline-First Sync
Instant Delivery Engine: Real-time Socket.IO messaging with automatic reconnect and delta-sync (afterId) so missed messages sync seamlessly without reopening chats.
Persistent Offline Outbox: Send messages even on weak or temporarily dropped connections — queued locally in FIFO order with idempotent clientMsgId deduplication so retries never create duplicate messages.
Live Presence & Receipts: Real-time online status, last seen, typing & audio-recording indicators, and monotonic delivery/read ticks (Sending → Sent → Delivered → Read), including background delivery ticks when the app is closed.
Complete Chat Actions:
Smooth Swipe-to-Reply with quoted text & media thumbnails
Emoji Reactions, Starred Messages, and Pinned Messages banner
Edit Messages (within 15 minutes) & Delete for Me / Delete for Everyone
Multi-Chat Forwarding to contacts and groups
Disappearing Messages timer (Off, 24 hours, 7 days, 90 days)
In-Chat & Server-Wide Search, Draft Saving, Pin, Mute, and Archive chats
Polished Chat Input: Auto-expanding borderless message bar with a smooth Emoji ↔ Keyboard toggle, Dark/Light emoji tray, and crisp WhatsApp-style send/receive bubble animations.
📞 HD Voice & Video Calling
1-to-1 Voice & Video Calls: Powered by Unified-Plan WebRTC + Coturn relay with seamless mid-call Voice → Video upgrade requests.
Thermal-Cool 24fps Adaptive Video Engine: Automatically balances video quality (HD+, HD, SD, Lite) silently in the background based on real-time RTT, jitter, packet loss, and device CPU thermals — keeping the phone cool on long calls while prioritizing clear Opus FEC voice.
Real-Time GPU Portrait Face Glow Filters: 1-tap Natural, Studio, Warm, and Off lighting presets for crisp, clear video in low-light and indoor conditions.
Smart Network Handover: 20-second server reconnect grace period, glare-free ICE restarts across Wi-Fi ↔ 5G/4G switches, media-stall recovery watchdog, and Android Low-Latency Wi-Fi Lock.
Native Android Calling Experience:
Bluetooth & Headset-Safe Audio Routing (Android 12–16 setCommunicationDevice + Audio Route Picker)
Hardware Ear-Proximity Screen-Off during earpiece voice calls
Lockscreen Incoming Call UI with pre-answer Mute and Camera On/Off controls
Minimizable Floating Call Overlay so you can browse chats while staying on a call
Saved Contact Identity: Displays your saved phonebook contact name and cached profile photo on calls
🖼️ Rich Media, In-App Editor & Offline Disk Cache
In-App Photo, Video & Document Editor:
Photos: Crop (Free, 1:1, 4:3, 16:9), rotate, freehand draw/mark with color palette & undo, draggable text overlays, captions, and View Once mode
Videos: Playback preview, mute toggle, and interactive clip range trimmer
Documents: Preview and rename files before sending
Hybrid Camera & Multi-Media Albums: Tap for photo or hold for video (up to 60s), flash toggle, camera flip, recent gallery strip, and multi-select sharing (up to 20 items) auto-grouped into clean media grids.
Full-Screen Media Viewer: Hero transitions, double-tap & pinch-to-zoom, swipe-down dismiss, inline Reply, quick emoji reactions, Star, Forward, and Save to Gallery.
0ms Local Caching & Gallery Sync: Permanent local disk cache for profile photos and attachments (MediaCacheService) plus Android Gallery sync (Pictures/Haal Chaal & Movies/Haal Chaal).
All Attachment Types Supported:
🎤 Voice Notes & Audio with interactive waveform scrubbing and 1x / 1.5x / 2x speed control
📄 Documents (PDF, DOC, XLS, PPT, ZIP, etc.) opened natively on device
📍 Location Sharing with map card, coordinates, View Map, and Directions
👤 Contact Cards with direct Call and Copy actions
📊 Interactive Polls with single/multiple choice live voting and animated vote progress bars
⭕ 24-Hour Status / Stories
Multi-Format Updates: Share photos, videos with captions, or styled Text Statuses (10 rich gradient palettes, 5 typography styles, adjustable font size).
Live Segmented Status Rings: Unseen Green and viewed Grey multi-arc status rings synced live across the Updates tab, Chats list, and ChatRoom header. Tapping a contact's avatar with an active status lets you choose View status or View profile photo.
Full-Screen Story Viewer: Hold-to-pause, swipe-down dismiss, cross-contact continuous playback, quick emoji reactions, direct replies, forwarding, privacy controls (My contacts / Hide from everyone), and a live Viewed by list.
🔔 Smart Notifications & Quick Actions
Rich MessagingStyle Notifications: Stacked message previews displaying your saved phonebook contact name, the sender's circular profile photo, and a clean monochrome HA status bar icon across all Android OEMs.
Direct Inline Reply & Mark as Read: Reply directly from the notification shade or mark chats as read — works reliably in foreground, background, and terminated states via a 3-tier delivery fallback (live Socket → REST with auto JWT refresh → transient Socket).
Missed Call Alerts: Dedicated Missed Voice & Video Call notifications with stacked missed counts and 1-tap Call back and Message actions.
Clean Back Navigation: Opening any chat from a notification and pressing Back cleanly returns to the Chats screen with zero duplicate layers.
📤 Native Android Share Sheet Integration
Share from Anywhere: Haal Chaal appears directly in Android's system Share menu from Gallery, Chrome, YouTube, Files, and other apps.
Multi-Format & Multi-Chat: Share single or multiple photos, videos, documents, audio files, links, and text to one or multiple chats/groups — with captioning and in-app media editing before sending.
🎨 Personalization, Contacts & Privacy
Adaptive Light & Deep Obsidian Dark Theme: Automatically follows your system theme across all screens (Chats, Status, Contacts, Profile, Media Viewer, and Sheets) with calibrated typography and purposeful WhatsApp-style haptics.
Custom Photo Wallpapers: Pick any photo from your device Gallery as a chat wallpaper, adjust readability with a live Wallpaper Dimming slider, apply to individual chats or all chats, or choose from built-in doodle and solid presets.
Smart Contacts & Profile Sync: Syncs registered Haal Chaal contacts, lets you invite friends easily, live-syncs avatar/name/about updates across all screens, connects WhatsApp/Instagram links, and includes a built-in Media Cache Storage Manager.
Security & Privacy: Encrypted token storage, JWT refresh-token session management, biometric app lock support, block/report controls, and dynamic call-only lockscreen wake so private chats stay locked behind device security.
🆕 What's New in v1.0.11
Direct Video Call Stability (Android 10–16): Fixed direct incoming/outgoing video call crashes by stabilizing RTCVideoView SurfaceTextures across PiP transitions, removing Camera2 double-open conflicts, and hardening Android 12–16 AudioManager / Bluetooth SCO routing.
Cooler Long Video Calls: Thermal-safe 24fps video engine + lightweight zero-blur glass control dock with 5-second auto-hide.
Bulletproof Notification Replies & Navigation: 3-tier inline notification reply engine with ProGuard protection, dedicated Missed Call notifications (Call back / Message), and fixed Back-button white screen when opening chats from notifications.
System Share Sheet & Custom Wallpapers: Added native Share to Haal Chaal support from any Android app, custom Gallery chat wallpapers with dimming slider, smooth send/receive message animations, polished Emoji/Keyboard toggle, and refined global fonts & haptics.
📲 Download & Installation
Go to the Releases page.
Download the latest haalchaal-v1.0.11.apk (arm64-v8a) asset.
Open the downloaded .apk file on your Android phone.
If prompted, enable Install unknown apps for your browser or file manager.
Tap Install / Update — updating over an older Haal Chaal build preserves your local chats and login session.
📋 Requirements & Permissions
Requirement
Details
Android Version
Android 8.0 (API 26) or higher — tested up to Android 16
Architecture
arm64-v8a
Permissions
Notifications, Contacts (display saved names & find friends), Microphone & Camera (calls, voice notes, camera), Photos/Media (sharing & gallery sync), Location (optional, only when sharing location)
🤝 Feedback & Bug Reports
Found a bug or have a feature suggestion? Open an issue in the Issues tab with your Android version, device model, and steps to reproduce.

Designed & built with ❤️ in India by Ankit Shrivastav.

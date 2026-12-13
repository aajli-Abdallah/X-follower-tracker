# X Follower Tracker & Enhancer

<p align="center">
  <strong>Manifest V3 Chrome & Edge extension for X (Twitter) with 0ms follower badges, inline CRM tagging, smart anti-spam filters, thread unroller, and video speed tools.</strong>
</p>

<p align="center">
  <a href="https://github.com/aajli-Abdallah/X-follower-tracker/releases/tag/v3.0.0"><img src="https://img.shields.io/badge/Release-v3.0.0-indigo.svg" alt="Version 3.0.0" /></a>
  <img src="https://img.shields.io/badge/Platform-Chrome%20%7C%20Edge%20%7C%20Brave%20(MV3)-blue.svg" alt="Manifest V3" />
  <img src="https://img.shields.io/badge/Store-Chrome%20Web%20Store-blueviolet.svg" alt="Chrome Web Store" />
  <img src="https://img.shields.io/badge/Privacy-100%25%20Local%20%7C%200%20Extra%20Requests-success.svg" alt="100% Local" />
  <img src="https://img.shields.io/badge/License-MIT%20%C2%A9%202026-amber.svg" alt="MIT License" />
</p>

---

**X Follower Tracker & Enhancer** is a high-performance Chromium extension (Manifest V3) available on the [Chrome Web Store](https://chromewebstore.google.com/detail/x-follower-badge/ndhpilocfkkgojkbamejgngmmnfaljin). It enriches your X (Twitter) timeline with **0ms instant follower badges**, **trust & quality signals**, **inline CRM user tags & private notes**, **smart feed filtering & anti-spam shields**, a **distraction-free thread unroller**, and a **video speed power suite**—without making extra API requests or sending data off your browser.

---

## 📖 Table of Contents
- [Highlights & Principles](#-highlights--principles)
- [Key Features](#-key-features)
  - [Zero-Network Request Interceptor & Badges](#-zero-network-request-interceptor--badges)
  - [Smart Feed Filtering & Anti-Spam Engine](#-smart-feed-filtering--anti-spam-engine)
  - [Thread Unroller & Reader Mode](#-thread-unroller--reader-mode)
  - [CRM-Lite Tags, Private Notes & Hover Card](#-crm-lite-tags-private-notes--hover-card)
  - [Video Speed Controller & Power Tools](#-video-speed-controller--power-tools)
- [Design & User Experience](#-design--user-experience)
- [Privacy & Offline First](#-privacy--offline-first)
- [Technical Architecture](#-technical-architecture)
- [Documentation & Blueprint](#-documentation--blueprint)
- [Changelog & Releases](#-changelog--releases)
- [Roadmap](#-roadmap)
- [Author](#-author)

---

## 💡 Highlights & Principles

- **Zero Extra Network Requests (0ms Latency):** Passively extracts author metadata from X's native GraphQL timeline responses (`HomeTimeline`, `TweetDetail`, `UserTweets`) and DOM React Fiber in the `MAIN` world—zero rate limits and immune to stale Query IDs.
- **100% Local CRM & Filtering:** All custom tags, private notes, muted keywords, and filter rules stay strictly in local browser storage with 1-click CSV/JSON export.
- **Modal & Fullscreen Aware:** Video overlays automatically hide behind lightbox dialogs and attach cleanly in native HTML5 fullscreen.

---

## 🎯 Key Features

### ⚡ Zero-Network Request Interceptor & Badges
- **Instant Follower Badges:** Displays follower counts directly beside usernames across timelines and replies.
- **Trust & Quality Signals:** Shows follower-to-following ratio (`🎯 14.5x`) and flags newly created accounts (<30 days, `🐣 New`).
- **Auto-Expand "Show more":** Automatically unfolds long posts across your timeline.

### 🛡️ Smart Feed Filtering & Anti-Spam Engine
- **Filter Action Modes:** Dim opacity (down to `0%` with permanent hover lock), collapse into a 1-line reveal bar (`🔇 Filtered · Show`), or hide completely.
- **Tag-Based Rules:** Highlight `[VIP]`, `[Founder]`, `[VC]`, `[Dev]` posts with an accent bar, and auto-filter `[Spam]` / `[Bot]` accounts.
- **Anti-Spam Shields:** Filter low-follower Blue-Check accounts, low follower/following ratio accounts, `🐣 New` accounts, and native Promoted/Ad posts.
- **Muted Keywords & Regex:** Filter posts by comma/newline-separated words or `/regex/i` patterns.

### 🧵 Thread Unroller & Reader Mode
- **Read Thread Pill:** Adds a `🧵 Read Thread` pill on thread pages powered by intercepted `TweetDetail` payloads + live DOM fallback.
- **Distraction-Free Reader Modal:** Font sizing (`A-` / `A+`), media previews, 1-click **Copy Markdown**, and **Save `.md`**.

### 🏷️ CRM-Lite Tags, Private Notes & Hover Card
- **Interactive Rich Hover Card:** Click any follower badge to view join date, account age, follower/following ratio, preset tags (`[Founder]`, `[VC]`, `[Dev]`, `[Recruiter]`, `[VIP]`, `[Spam]`), custom tags, and auto-saving private notes.
- **Popup CRM Directory:** Search, edit, delete, and export your tagged directory to **CSV** or **JSON**.

### 🎬 Video Speed Controller & Power Tools
- **On-Video Overlay:** Speed controls (`0.25x`–`4.0x`), custom presets, `±5s` seek jumps, Picture-in-Picture (PiP), native-resolution **PNG frame screenshot**, and **Audio Volume Booster (up to 300%)**.

---

## 🎨 Design & User Experience

- **GitHub/X Dark Theme Popup:** Tabbed extension dashboard (Settings, Filters, Video, CRM Directory, Engine status).
- **Non-Intrusive Timeline Pills:** Compact badges and subtle opacity dimming that preserve timeline readability.

---

## 🔒 Privacy & Offline First

All intercepted metadata, CRM tags, private notes, and filter configurations are processed and stored **100% locally** in your browser. Zero external servers, zero telemetry, and zero tracking.

---

## 🏗️ Technical Architecture

- **Standard:** Chrome Extension Manifest V3 (`x-follower-badge/manifest.json`)
- **Core Files:** `interceptor.js` (`MAIN` world GraphQL sniffer), `content.js` (DOM observer, badge injector, thread unroller, video tools), `styles.css`, `popup.html`, `popup.css`, `popup.js`
- **Browsers:** Google Chrome, Brave, Microsoft Edge, and Chromium-based browsers

---

## 📚 Documentation & Blueprint

- [`x-follower-badge/README.md`](x-follower-badge/README.md) &ndash; Extension package notes, installation steps, and architecture file reference.

---

## 📦 Changelog & Releases

Releases are available under GitHub [Releases](https://github.com/aajli-Abdallah/X-follower-tracker/releases):
- [X-follower-tracker v3.0.0](https://github.com/aajli-Abdallah/X-follower-tracker/releases/tag/v3.0.0) &ndash; Smart Feed Filtering & Anti-Spam Engine (Filters tab) and Thread Unroller & Reader Mode with Markdown export.
- [X-follower-tracker v2.0.4](https://github.com/aajli-Abdallah/X-follower-tracker/releases/tag/v2.0.4) &ndash; Fixed modal/lightbox video speed pill leaks, occlusion testing, and native fullscreen support.
- [X-follower-tracker v2.0.3](https://github.com/aajli-Abdallah/X-follower-tracker/releases/tag/v2.0.3) &ndash; Video Speed Controller, PiP, frame screenshots, and 300% audio boost.
- [X-follower-tracker v2.0.2](https://github.com/aajli-Abdallah/X-follower-tracker/releases/tag/v2.0.2) &ndash; Permanent dimmer lock on hover and React Fiber extraction engine.

---

## 🗺️ Roadmap

- [x] **v2.0.0 – v2.0.4:** Zero-network interceptor, CRM-Lite tags & notes, React Fiber extraction, video speed power suite, modal/fullscreen fixes.
- [x] **v3.0.0:** Smart feed filtering & anti-spam shields, Thread Unroller & Markdown Reader Mode.
- [ ] **Future:** Custom filter presets export/import and keyboard navigation in Thread Reader.

---

## 👤 Author

**AAJLI Abdallah**  
- 📧 Email: [ingenieur.aajli@gmail.com](mailto:ingenieur.aajli@gmail.com)  
- 🐙 GitHub: [@aajli-Abdallah](https://github.com/aajli-Abdallah)  
- 🌐 Website: [aajli.com](https://aajli.com)  

© 2026 AAJLI Abdallah. All rights reserved.

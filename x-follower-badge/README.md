# X Follower Tracker & Enhancer (v3.0.0)

A powerful, lightweight Chromium extension (Manifest V3) that enriches your X (Twitter) experience with real-time author follower badges, trust & quality signals, inline CRM tagging & private notes, smart feed filtering, distraction-free thread unroller, video speed power suite, and automatic "Show more" post expansion.

## 🚀 What's New in v3.0.0

- 🛡️ **Smart Feed Filtering & Anti-Spam Engine** (new **Filters** tab):
  - **Filter Action Modes**: Dim opacity, collapse into a 1-line reveal bar (`🔇 Filtered · Show`), or hide completely.
  - **Tag-Based Rules**: Highlight `[VIP]`, `[Founder]`, `[VC]`, `[Dev]` posts with an accent bar, and auto-filter `[Spam]` / `[Bot]` tagged accounts.
  - **Anti-Spam Shields**: Filter low-follower Blue-Check accounts, low follower/following ratio accounts, `🐣 New` (<30d) accounts, and native Promoted/Ad posts.
  - **Muted Keywords & Regex**: Filter posts by comma/newline-separated words or `/regex/i` patterns.
- 🧵 **Thread Unroller & Reader Mode**:
  - Adds a **`🧵 Read Thread`** pill on thread pages powered by intercepted `TweetDetail` GraphQL payloads + live DOM fallback.
  - Opens a clean, distraction-free Reader Modal with font sizing (`A-`/`A+`), media previews, 1-click **Copy Markdown**, and **Save `.md`**.

## 🚀 What's New in v2.0.4

- 🎯 **Fixed Full-Format & Modal Video Speed Pill Leak**:
  - Eliminated speed pills from background/feed videos showing up in the middle of full-format (lightbox / media viewer) videos.
  - Added active modal/layer detection (`#layers [role="dialog"]`) to cleanly hide background video overlays when opening full-format media.
  - Implemented viewport occlusion testing (`xvsIsElementOccluded`) to prevent hidden or covered videos from displaying floating pills.
  - Added HTML5 native fullscreen support: overlays attach directly to the fullscreen element and hide background videos.
  - Integrated SPA navigation hooks (`popstate`, `pushState`, `replaceState`, `Escape` key) to instantly refresh overlay visibility during page transitions.

## 🚀 What's New in v2.0.3

- 🎬 **Video Speed Controller**: Floating on-video overlay with speed stepping (0.25x–4.0x), custom presets, ±5s seek jumps, Picture-in-Picture, frame screenshots (PNG), and audio boost up to 300%.
- 🎛️ **Dedicated Video Settings Tab**: Configure presets, overlay position, compact pill mode, and audio boost from the popup dashboard.
- ⚡ **Auto-Hide & Subtitle Safe**: Overlays fade out cleanly when idle and avoid tiny preview avatars.

## 🚀 What's New in v2.0.2

- 🔒 **Permanent Dimmer Lock on Hover**:
  - Fixed Twitter's React component re-renders that previously stripped the dimmed class when hovering.
  - Implemented CSS `:has(.xfb-badge-group[data-dimmed="true"])` selector targeting child badge elements that React cannot wipe.
  - Locked `:hover` opacity directly to `--xfb-dim-opacity` so low-follower posts strictly stay dimmed.
  - Slider range now extends all the way down to `0%` for complete post hiding.
- 🎛️ **Enhanced Dimmer Controls**:
  - **Customizable Dimmed Opacity**: Slider to adjust opacity from 0% to 80% (default: 25%).
  - **Optional Hover Restore**: Dedicated toggle if you ever want hover to restore full opacity.
- ⚡ **React Fiber Extraction Engine**: Instant 0ms badge rendering directly from DOM React components with zero network requests.

## 🛠️ Installation (Developer Mode)

1. Open `chrome://extensions` (or `edge://extensions`, `brave://extensions`).
2. Turn on **Developer mode** in the top-right corner.
3. Click **Load unpacked** and select this `x-follower-badge` directory.
4. Open [x.com](https://x.com) (make sure you are logged in).

## 📁 Architecture Files

- `manifest.json` — Manifest V3 configuration, permissions, and MAIN-world content scripts.
- `interceptor.js` — Zero-network payload sniffer running in MAIN world (page context).
- `content.js` — DOM observer, badge injector, CRM manager, and hover card engine.
- `popup.html` — Tabbed settings UI (Settings, CRM Directory, Engine status).
- `popup.css` — Modern GitHub/Twitter dark theme styling.
- `popup.js` — Popup controller, search filter, export handlers, and live storage sync.
- `styles.css` — Badge pills, tag badges, hover card, and dimmer styles.
- `icons/` — Pixel-perfect 16px, 48px, and 128px extension icons.

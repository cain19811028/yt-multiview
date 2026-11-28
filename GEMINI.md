# GEMINI.md

## Project Overview

`yt-multiview` is a zero-build, single-file Single-Page Application (`index.html`) designed as a dark-glassmorphism broadcast control room for monitoring up to 12 YouTube live streams simultaneously (primarily tailored for Taiwan election broadcasts).

## Architecture & Tech Stack

- **Single Entry Point**: All markup, styles, and logic live in `index.html` (no bundler, build step, or `package.json`).
- **CDN Dependencies**: Tailwind CSS Play CDN (`cdn.tailwindcss.com`), Lucide Icons UMD, `html2canvas@1.4.1`, Google Fonts (`Inter`, `Noto Sans TC`, `JetBrains Mono`), and YouTube Official IFrame Player API (`https://www.youtube.com/iframe_api`).
- **State Persistence**: Stored in `localStorage` under `yt_multiview_state_v1` (`layout` + `streams[]`). Restored streams always initialize muted to comply with browser autoplay policies.

## Key Implementation Invariants

- **Incremental Grid DOM Updates**: Never replace `#video-grid` via `innerHTML` when adding/removing streams or switching layouts (`Auto`, `2x2`, `3x2`, `3x3`, `4x3`). Modifying sibling nodes reloads active YouTube iframes and interrupts live playback.
- **YouTube Origin Safety**: Always pass `enablejsapi=1` and dynamically set `origin` only when `window.location.origin` is valid (not `file://` or `'null'`). Maintain the direct `youtube.com/embed/{VIDEO_ID}` + `postMessage` fallback if the IFrame API script fails or times out.
- **Dual Screenshot Engine**:
  - Primary click on `#screenshot-btn` triggers `captureLiveDisplayFrame()` (`navigator.mediaDevices.getDisplayMedia` with `preferCurrentTab: true`) so live cross-origin video pixels are captured directly.
  - Secondary option (`captureTacticalSnapshot()`) uses `html2canvas` with CORS-safe pre-cached `DataURL` thumbnails inside `onclone` as a permission-free fallback.
- **XSS / DOM Safety**: Render dynamic stream metadata (`title`, `channelName`, toast text) via `textContent` rather than raw HTML interpolation.

## Verification

- Validate inline `<script>` syntax with Node (`vm.Script`) and verify `document.getElementById` bindings against HTML IDs after edits.
- Serve over HTTP (`python -m http.server 8080`) when testing YouTube `origin` checks and `getDisplayMedia` in a browser.

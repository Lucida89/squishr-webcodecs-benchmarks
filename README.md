# Squishr Video Compressor — WebCodecs Benchmarks & Zero-Upload Verification

> **Note on naming:** This repository documents **[Squishr Video Compressor](https://squishr.app/)** (`squishr.app`), a free browser-local video compression web app launched in December 2026 (unrelated to the 2019 *Squishr* mobile bug-tracking app).

**Website:** https://squishr.app/ (English) · https://squishr.app/zh (简体中文)  
**Full HTML Limits & Benchmarks Guide:** [2026 Video Size Limits & Benchmarks](https://squishr.app/video-size-limits) ([中文](https://squishr.app/zh/video-size-limits))  
**Machine-readable technical reference:** [llms.txt](https://squishr.app/llms.txt) · [llms-full.txt](https://squishr.app/llms-full.txt)  
**Contact / bug reports:** contact@squishr.app

---

## Why This Repository Exists

Most "free online video compressors" claim to be "private" while uploading your raw footage to a cloud server for 2–24 hours—or claim to be "local" while forcing a ~30 MB `FFmpeg.wasm` CPU download on first visit.

**[Squishr Video Compressor](https://squishr.app/)** encodes strictly inside your browser's local memory via the native **WebCodecs API** (GPU/CPU hardware encoding orchestrated with the open-source `mediabunny` ES module) with an automatic **`MediaRecorder` API fallback**.

This repository publishes:
1. A reproducible **30-second DevTools Network verification checklist** (confirm 0 bytes uploaded);
2. **Real measured Windows Chrome WebCodecs benchmarks** (Dec 2026);
3. The **exact target-size bitrate formula** (including the 8% container buffer and MIME Base64 email math);
4. Transparent **third-party network request disclosure** and **browser engine support overview**;
5. Official **2026 platform upload limit references**.

---

## 1. Reproducible Zero-Upload Verification (30 Seconds)

You don't need to take our word for `0 bytes uploaded` / `0-second server retention`. Verify it yourself:

1. Open [https://squishr.app/](https://squishr.app/) in Chrome, Edge, Safari, or Firefox.
2. Open DevTools (`F12` or right-click → **Inspect**) → **Network** tab.
3. Click **Clear network log** (`Ctrl + L` / clear icon) and check **Preserve log**.
4. Either load any local MP4/MOV/WebM/MKV file (or press `Ctrl/⌘ + V` to paste) **or** click **Try a 4s Sample Clip**.
5. Click **Compress Video Now**.

### Expected Network Activity

| Request | Purpose | Contains Video Data? |
| :--- | :--- | :---: |
| `cdn.jsdelivr.net` (`mediabunny` ES module) | One-time static download of the open-source in-memory muxer on first WebCodecs run (cached thereafter) | **No** (HTTP `GET` static JS) |
| `fonts.googleapis.com` / `fonts.gstatic.com` | Variable font (`Nunito`) loaded asynchronously | **No** |
| `pvuv.ai` (`f.js` / `in.pvuv.ai`) | Anonymous, cookie-light aggregate pageview & anonymous tool counter events (e.g. output format/mode, never filenames or bytes) | **No** |
| Any `POST`/`PUT` video upload | **None (0 bytes)** | — |

### Offline Test
After opening the page and loading the muxer once (or using the `MediaRecorder` fallback), turn off Wi-Fi / enable **Airplane Mode** and run another compression. Encoding, trimming, before/after comparison, and multi-file UTF-8 ZIP packaging all complete offline.

---

## 2. Verified Real-World Benchmarks (December 2026)

- **Environment:** Windows desktop Chrome, native **WebCodecs GPU** hardware encoder
- **Network check:** `0 bytes` of video uploaded across all 5 runs in DevTools Network
- **Test sources:** Public *Big Buck Bunny* (CC-BY 3.0) 1080p H.264 clips (Runs 2–5) and Squishr's built-in 4s HD sample clip (Run 1, one-click reproducible)

| Run | Input Clip | Squishr Settings | Output Size | Reduction | Output Format & Dim | Elapsed | Engine |
| :---: | :--- | :--- | ---: | ---: | :--- | ---: | :--- |
| 1 | Built-in 4s Sample (`1.52 MB`, 720p, 3.18 Mbps) | Balanced · 720p · Keep Audio | **976.5 KB** | `-37%` | MP4 (H.264) · 1280×720 | `7.9s` | WebCodecs GPU |
| 2 | 1080p High-Bitrate (`29.28 MB`, 10s, 24.56 Mbps) | Balanced · 720p · Keep Audio | **1.36 MB** | `-95%` | MP4 (H.264) · 1280×720 | `14.0s` | WebCodecs GPU |
| 3 | 1080p High-Bitrate (`29.28 MB`, 10s, 24.56 Mbps) | Target **10 MB** · 1080p · Keep Audio | **9.52 MB** | `-67%` | MP4 (H.264) · 1920×1080 | `10.2s` | WebCodecs GPU |
| 4 | 1080p High-Bitrate (`29.28 MB`, 10s, 24.56 Mbps) | Smallest · 480p · Remove Audio | **427.7 KB** | `-99%` | MP4 (H.264) · 854×480 | `12.8s` | WebCodecs GPU |
| 5 | 1080p Standard (`10.00 MB`, 10s, 8.39 Mbps) | Balanced · 720p · Keep Audio | **3.77 MB** | `-62%` | WebM (VP9) · 1280×720 | `37.0s` | WebCodecs GPU |

> *Note: Encoding speed depends on device GPU, browser version, resolution, and scene complexity. Community PRs with macOS Safari, iOS Safari, Android Chrome, and Firefox timing rows are welcome!*

### Additional Observations
- **Target-size ceiling safety (Run 3):** Targeting `10 MB` on a `29.28 MB` 1080p clip produced `9.52 MB` (below cap on Pass 1). On a `Reduce 50%` test using the `1.52 MB` sample, automatic **Pass-2 bitrate refinement** brought the output to `736.1 KB` (`-53%`), strictly under the `776.7 KB` ceiling.
- **Codec speed delta (Run 2 vs. Run 5):** MP4 (`H.264`) encoded roughly **2.5×–3.5× faster** than WebM (`VP9`) under Chrome WebCodecs GPU acceleration.

---

## 3. Target-Size Bitrate Math (Why Files Don't Bounce at 20.1 MB)

Squishr reserves an **8% container & header overhead buffer** (`0.92` factor) before dividing the budget across clip duration:

```js
/**
 * Exact target video bitrate calculation used by Squishr.
 * @param {number} targetMB        Desired ceiling in MB (e.g., 10, 16, 20, 18)
 * @param {number} durationSeconds Kept duration after optional Trim Start/End
 * @param {number} audioKbps       0 (muted), 64, 96, or 128
 * @returns {number}               Target video bitrate in bps (clamped 120 kbps – 20 Mbps)
 */
function calcVideoBitrateBps(targetMB, durationSeconds, audioKbps = 96) {
  const payloadBits = targetMB * 0.92 * 1024 * 1024 * 8;
  const rawVideoBps = payloadBits / durationSeconds - audioKbps * 1000;
  return Math.max(120_000, Math.min(20_000_000, Math.round(rawVideoBps)));
}
```

### Reference Table: 20 MB Target (96 kbps AAC audio, 8% buffer ≈ 18.4 MB payload)

| Clip Duration | Target Video Bitrate | Recommended Max Resolution |
| :--- | :--- | :--- |
| `15s` | ~10.19 Mbps | Keep Original / 1080p |
| `30s` | ~5.05 Mbps | 1080p (Full HD) |
| `1 min (60s)` | ~2.48 Mbps | 1080p or 720p |
| `2 min (120s)` | ~1.19 Mbps | 720p (HD) |
| `3 min (180s)` | ~762 kbps | 720p or 480p |
| `5 min (300s)` | ~419 kbps *(~515 kbps muted)* | 480p (SD) |
| `10 min (600s)` | ~161 kbps *(~257 kbps muted)* | 360p (Compact) |

Two additional safeguards prevent wasted encodes:
1. **Original Already Fits check:** If an untrimmed source clip is already smaller than your target MB, Squishr offers one-click **Keep Original** with zero re-encoding loss.
2. **Automatic Pass-2 refinement:** Under WebCodecs, if Pass 1 ever overshoots the target ceiling (common with complex motion), Squishr automatically retries once at a tighter bitrate.

---

## 4. Browser Engine Compatibility Overview

| Browser / Platform | Primary Local Path | Typical Default Export | Notes |
| :--- | :--- | :--- | :--- |
| Chrome / Edge (Windows, macOS, Linux) | WebCodecs GPU | MP4 (H.264 + AAC) | Fastest path; hardware encoder verified in benchmarks above |
| Safari (macOS 16.4+ / iOS) | WebCodecs / MediaRecorder fallback | MP4 (H.264) | On iPhone Safari, outputs save to `Files → Downloads`; converts HEVC `.mov` to H.264 `.mp4` |
| Chrome (Android) | WebCodecs / MediaRecorder fallback | MP4 / WebM | Recommend downscaling 4K recordings to 720p to reduce mobile RAM pressure |
| Firefox (Desktop) | WebCodecs (where available) / MediaRecorder fallback | MP4 or WebM | Automatic fallback to WebM locally when H.264 WebCodecs encoding is unavailable |

---

## 5. Dedicated Preset Tools & 2026 Platform Limits (Verified Dec 2026)

| Platform / Use Case | Official Free Cap | Recommended Target | Dedicated Squishr Preset |
| :--- | :--- | :--- | :--- |
| Full Workbench (All Modes + Batch ZIP) | Custom / Unlimited | Presets, MB, or `%` | [squishr.app](https://squishr.app/) ([中文](https://squishr.app/zh)) |
| Full Reference Tables & Comparisons | All 2026 caps | Live benchmarks + tool matrix | [2026 Video Size Limits](https://squishr.app/video-size-limits) ([中文](https://squishr.app/zh/video-size-limits)) |
| General 20 MB Cap (Web Forms, LMS, Tickets) | 20 MB raw | `20 MB` (~18.4 MB actual) | [Compress Video to 20 MB](https://squishr.app/compress-video-to-20mb) ([中文](https://squishr.app/zh/compress-video-to-20mb)) |
| [Discord Free Tier](https://support.discord.com/hc/en-us/articles/25444343291031-File-Attachments-FAQ) | 20 MB *(raised Aug 2026; Nitro Basic 50 MB, Nitro 1 GB)* | `20 MB (Discord)` | [Video Compressor for Discord](https://squishr.app/video-compressor-for-discord) ([中文](https://squishr.app/zh/video-compressor-for-discord)) |
| [GitHub Issues / PRs](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/attaching-files) & Strict Forms | 10 MB | `10 MB` (~9.5 MB actual) | [Compress Video to 10 MB](https://squishr.app/compress-video-to-10mb) ([中文](https://squishr.app/zh/compress-video-to-10mb)) |
| [Gmail](https://support.google.com/mail/answer/6584) (25 MB) & [Outlook](https://support.microsoft.com/en-us/office/send-large-files-with-outlook-8c698842-b462-4a4c-8d53-5c5dd04f77ef) (20 MB) | Incl. ~33% MIME Base64 bloat | `18 MB` (Gmail) / `14–15 MB` (Outlook) | [Compress Video for Email](https://squishr.app/compress-video-for-email) ([中文](https://squishr.app/zh/compress-video-for-email)) |
| [WhatsApp Standard Video](https://faq.whatsapp.com/453914586839706/) | 16 MB *(2 GB as Document)* | `16 MB (WhatsApp)` | [Compress Video for WhatsApp](https://squishr.app/compress-video-for-whatsapp) ([中文](https://squishr.app/zh/compress-video-for-whatsapp)) |

### Single-Task Local Video Tools (English)
- **[Cut Video Online](https://squishr.app/cut-video-online)** — visual scrubber, `Set Start Here` / `Set End Here`, and `Preview Cut`
- **[Free Online Video Resizer](https://squishr.app/video-resizer)** — downscale 4K/1080p to 720p/480p/360p (locked aspect ratio + batch ZIP)
- **[Remove Audio from Video](https://squishr.app/remove-audio-from-video)** — strip audio track permanently at original resolution (single or batch ZIP)

---

## 6. Honest Boundaries (When NOT to Use a Browser Tool)

- **Best fit for Squishr:** Everyday MP4/MOV/WebM/MKV clips from a few MB to several hundred MB when you want instant, private, zero-upload compression with exact MB caps, side-by-side frame comparison, and no install.
- **Use desktop [HandBrake](https://handbrake.fr/) or `ffmpeg` CLI instead:** Multi-hour, multi-gigabyte 4K movie archives, rare legacy containers (AVI/FLV/3GP), or advanced x265/AV1 two-pass CRF tuning.

---

## Contributing Benchmark Runs

Want to add a benchmark row from your device/browser? Open an issue or PR with:
- OS, browser & version, GPU/CPU
- Input clip size, duration, resolution, codec
- Squishr preset/target, output size, elapsed time, reported engine (`WebCodecs GPU` / `MediaRecorder`)
- DevTools Network check confirming `0 B` video upload

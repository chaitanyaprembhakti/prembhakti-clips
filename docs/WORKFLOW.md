# Clip Production & Captioning Workflow (Clip Studio v2)

This repository hosts documentation, the **Source Video Coverage Ledger**, the **Master Clips Catalog** (consumed live by the Prem Bhakti Admin Panel), and GitHub Release index links for curated **9:16 vertical short clips** (YouTube Shorts, Instagram Reels, Facebook Reels, WhatsApp Status) from Satsang and Shrimad Bhagwat Katha discourses.

---

## 1. Clip Studio v2 Pipeline Overview

Clips are produced locally on native Windows using `C:\cpbs-admin\tools\clip_studio\` (`Ledger Check -> Clean Source Slice -> Groq whisper-large-v3 Acoustic Word Sync -> Tail-Speech Safety Guard -> Ticker-Free 9:16 Framing -> 80px HarfBuzz Devanagari Captions -> Devotional Bansuri+Tanpura BGM -> 4.5s Social Outro v2 -> 6-Frame + Audio QC -> Release & Admin Sync`):

1. **Source Ledger & Topic Completeness**
   - Every long YouTube source video and clipped timestamp interval is logged in [`registry/source_videos.json`](registry/source_videos.json) and summarized in [`docs/SOURCE-COVERAGE.md`](docs/SOURCE-COVERAGE.md).
   - Smart 2-Tier Duration Policy:
     - **Universal (`<= 90s` incl. outro):** Native across WhatsApp Status, Facebook Reels API, Instagram Reels, and YouTube Shorts.
     - **Extended Short/Reel (`91s–178s` incl. outro):** Complete Katha prasangs strictly under YouTube's 3-minute Shorts cap. Long Kathas `> 180s` are cleanly split into Part 1 / Part 2 at natural pauses.
2. **Word-Level Acoustic Sync (`align.py`)**
   - Uses Groq `whisper-large-v3` millisecond word timestamps aligned to proofread Devanagari text so captions never drift ahead or lag behind speech.
   - Runs an acoustic speech-end check at the clip tail plus a `0.55s` breath hold so the closing card never cuts off a spoken word.
3. **Large Readable Devanagari Captions & Clean Framing (`render.py`)**
   - Renders `80px` `NotoSansDevanagari-Bold` `.ass` captions via FFmpeg `ass=...:shaping=complex` (HarfBuzz) in the platform-safe lower-third zone (`MarginV=385`), with live-stream bottom tickers cleanly cropped out.
4. **Serene Indian Devotional Audio & Social Outro v2**
   - Uses a copyright-free soft Bansuri + Tanpura devotional bed sidechain-ducked beneath speech (and zero added BGM on live Bhajan/Kirtan/Aarti clips).
   - Appends the 4.5-second closing card featuring the Prem Bhakti App logo, `श्री चैतन्य प्रेम भक्ति संघ`, `chaitanyaprembhakti.org`, and official **YouTube Subscribe**, **Facebook Follow**, and **Instagram Follow** cards.

---

## 2. Repository Layout

- **Git repository (`main` branch):** Documentation and lightweight JSON indexes only (`README.md`, `AGENTS.md`, `docs/`, `registry/clips_catalog.json`, `registry/source_videos.json`). No media binaries, caches, or credentials are ever committed to git.
- **GitHub Releases:** Organized into **one release per folder**, each containing the rendered `.mp4` clips and matching `.txt` descriptions.
- **Admin Panel Integration:** The Prem Bhakti Admin Panel (`Social Media → Reels & Shorts Manager`) reads `registry/clips_catalog.json` directly so every new or upgraded clip automatically appears for team scheduling and 3-platform publishing.

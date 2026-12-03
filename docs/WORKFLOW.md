# Clip Production & Captioning Workflow

This repository hosts documentation and release index links for curated **9:16 vertical short clips** (Reels, YouTube Shorts, WhatsApp Status) extracted from Satsang and Shrimad Bhagwat Katha discourses.

---

## 1. Pipeline Overview

Clips are produced locally using a customized self-hosted **SupoClip** pipeline (`Download -> Transcript & Proofreading -> 9:16 Face-Centered Reframing -> Word-Synced Devanagari Captions -> Outro -> Export`):

1. **Transcript Extraction & Proofreading**
   - Extracts timestamped Hindi (`hi-orig` / `hi`) captions or runs local CUDA Whisper (`small`) transcription.
   - Proofreads Sanskrit and Hindi terms before rendering so every burned-in subtitle and `.txt` description is accurate.
2. **Face-Centered 9:16 Reframing (`1080x1920`)**
   - Uses YuNet face detection with confidence-weighted area ranking so stage decorations never pull the crop off-center.
   - Runs a post-render framing verification pass across sampled frames before finalizing each clip.
3. **Devanagari Subtitles & Visual Polish**
   - Renders `.ass` word-synced captions with FFmpeg `ass=...:shaping=complex` (HarfBuzz) using `NotoSansDevanagari-Bold` so Devanagari conjuncts render cleanly.
   - Applies warm color grading, subtle slow zoom pushes, camera-cut transitions, a top/bottom progress indicator, and a soft ducked piano background bed.
4. **Closing Card**
   - Appends a 4.2-second closing card (`Shree Chaitanya Prem Bhakti Sangh` / `chaitanyaprembhakti.org`) with a smooth audio fade-out.

---

## 2. Repository Layout

- **Git repository (`main` branch):** Documentation only (`README.md`, `docs/`). No media binaries, caches, or credentials are stored in git.
- **GitHub Releases:** Organized into **one release per folder**, each containing the rendered `.mp4` clips, matching per-clip `.txt` description files, and a consolidated `_All_WhatsApp_Messages.txt` index.

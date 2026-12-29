# Prem Bhakti Clips (`prembhakti-clips`) — Agent Instructions

> **READ THIS BEFORE CREATING, FIXING, OR UPLOADING ANY CLIP.**
> Full specification and engine live in `C:\cpbs-admin\docs\CLIP-STUDIO.md` and `C:\cpbs-admin\tools\clip_studio\`.

## Absolute Rules

1. **Check the Source Video Coverage Ledger FIRST (`registry/source_videos.json` / `docs/SOURCE-COVERAGE.md`):**
   - Run `python C:\cpbs-admin\tools\clip_studio\ledger.py check-overlap --video-id <YT_ID> --start <S> --end <E>`.
   - Never re-cut an already-covered timestamp interval or topic unless explicitly upgrading a `v1` unuploaded clip to `v2`.
2. **NEVER Overwrite Already-Uploaded Clips (`lockedAlreadyUploaded: true`):**
   - Check `registry/clips_catalog.json`. Any clip marked `"lockedAlreadyUploaded": true` is already published on YouTube / Facebook / Instagram and must NOT be re-rendered or altered.
3. **Sacred §1.5 Guru Parampara & Naming Rules (Mandatory):**
   - Full official title: **`वर्तमान आचार्य श्री श्री हरे कृष्ण दास 'ब्रह्मचारी जी' महाराज`** (short: **`वर्तमान आचार्य जी महाराज`**).
   - Srila Gurudev: **`श्रील भक्तिशास्त्री जी महाराज`**.
   - **FORBIDDEN:** `भैया जी`, `पूज्यपाद भैया जी`, `पूज्यपाद` (for Vartmaan Acharya Ji), `#BhaiyaJi`, `CPBS`, `छपरी` (always **`छापरी (राजा प्रभुजी निवास)`**). No invocation headers unless explicitly asked.
4. **Clip Studio v2 Technical Standards (Mandatory):**
   - Render ONLY via `C:\cpbs-admin\tools\clip_studio\render.py` (native Windows Python + FFmpeg with `h264_nvenc` → `h264_qsv` → `libx264` auto-probe, `BELOW_NORMAL` priority, `threads=2`, zero WSL2).
   - Captions: **Unlimited local CUDA `faster-whisper` (`medium`, `int8`, `<=26s` silence-slicing)** with Groq `whisper-large-v3` fallback, mapped to proofread Devanagari text, **`80px` Noto Sans Devanagari Bold**, `MarginV=385` (safe lower-third zone), `shaping=complex`.
   - Framing: Crop out bottom stream tickers cleanly; speaker centered cleanly.
   - Audio: Soft devotional Bansuri+Tanpura BGM (`devotional_bansuri_tanpura.wav`) sidechain-ducked under speech; **ZERO BGM** on live Bhajan/Kirtan/Aarti (`is_musical: true`).
   - Tail Safety: Acoustic speech-end guard + `0.55s` breath hold so final words NEVER cut off before outro.
   - Outro: Append `cpbs_outro_v2_9x16.mp4` (`4.5s` — App logo + website + subtle single-row `40px` YouTube/Facebook/Instagram icons).
   - Duration (Smart 2-Tier): Standard clips **`<= 90s`** (All-4 platforms natively); complete Katha episodes **`<= 178s`** (strictly `< 3:00` for YouTube Shorts + IG Reels + FB Vertical Video); split `> 180s` Kathas cleanly into N parts (`<= 170s` target) at natural pauses.
   - **Cloud GPU Burst (Future 50–300+ clip batches):** Use `C:\cpbs-admin\tools\clip_studio\cloud_gpu_runner.py` (ephemeral self-deleting GCP Spot T4/L4 GPU on `damodardasshri@gmail.com` ONLY — **NEVER `cpbs-admin`**, `--dry-run` default, `--max-run-duration=3h` + `DELETE` + mandatory `--cleanup-check`; stage source MP4s on GCS/B2). See `C:\cpbs-admin\docs\CLIP-STUDIO.md` Section 5 (free Colab T4 fallback also documented).
5. **QC & Sync Before Finishing:**
   - Visually inspect `_hook`, `_sync25`, `_sync50`, `_sync80`, `_tail`, `_outro` frames and listen to `_tail_to_outro.mp3`.
   - Update `registry/source_videos.json` and run `python C:\cpbs-admin\tools\clip_studio\sync_repo.py --push` so GitHub Releases, `README.md`, `registry/clips_catalog.json`, and the **Prem Bhakti Admin Panel** stay 100% synced.
   - Never commit `.mp4` binaries, secrets, phone numbers, or API keys to git (MP4s belong ONLY in GitHub Releases).

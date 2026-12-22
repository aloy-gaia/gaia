# GAIA (Pre-Beta)

**GAIA** is a plug-and-play Windows x64 launcher and performance preset built to make the game playable on low-VRAM laptops.

> ⚠️ **Pre-Beta Hardware Scope:** This current pre-beta build (**v0.2**) is **specifically testing for 4 GB VRAM NVIDIA RTX 3050 laptops**. Other GPUs, desktop cards, AMD Radeon GPUs, and 6 GB/8 GB+ configurations are not officially tested or targeted in this version yet.

---

## Download
Grab the latest release and checksums from the **[Releases page](https://github.com/aloy-gaia/gaia/releases/latest)**.

---

## What Works in v0.2 (Pre-Beta)
- **4 GB RTX 3050 Laptop Tuning:** Automatically applies the 4 GB VRAM preset (~19 FPS riding, ~22 FPS standing on test hardware).
- **Visual Fixes (since v0.1.1):** Sharp roads, working indoor/house lighting (Ray Tracing stays enabled, raytracing off can break lighting and is currently being fixed), and fixed Photo Mode / phone black screen.
- **Simple Launcher:** Cleaner plug-and-play `Gaia.exe` workflow.

## First-Time Setup
1. Download **`Gaia-v0.2-win64.zip`** from the latest release.
2. **Unzip the entire folder first** — do **not** run `Gaia.exe` from inside the `.zip` file.
3. Open **`Gaia.exe`**. *(Windows SmartScreen may show a warning on first launch because the exe is unsigned — click **More info → Run anyway**.)*
4. Select your game folder. The 4 GB preset activates automatically.
5. Check the **Play** tab: if NVIDIA setup says **"Not set"**, click **"Set up"** once (requests Windows admin permission one time only).
6. Close web browsers (Chrome/Edge) to free up system RAM, keep your laptop **plugged into power**, and click **Play**.
7. **First launch takes a few minutes** while the shader cache builds (*"Prepared on Play"*). Do not close it—every launch after the first is much faster.

## Known Pre-Beta Limitations
- **Warning when turning ray tracing off:** Indoor lighting relies on RT and has no fallback lightmaps; forcing RT off turns interiors pitch black.
- **Texture quality on 4 GB VRAM:** Pushing past the ~3.3 GB usable VRAM pool will stream down texture detail. Lower Texture Detail or DLSS scale if you see blurry textures or stuttering.

## Verification & Credits
- Every release includes a **`SHA256SUMS.txt`** checksum file and a **VirusTotal** scan link.
- See **[CREDITS.md](https://github.com/aloy-gaia/gaia/blob/main/CREDITS.md)** for full project credits and acknowledgments.

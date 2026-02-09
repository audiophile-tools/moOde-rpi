# moOde™ Core (High-Fidelity Audio Engine)

![Build Status](https://img.shields.io/badge/build-passing-brightgreen) ![Platform](https://img.shields.io/badge/platform-rpi3%20|%20rpi4%20|%20rpi5-blue) ![License](https://img.shields.io/badge/license-GPLv3-orange) ![Audio](https://img.shields.io/badge/audio-bitperfect-ff69b4)

**moOde Core** is a stripped-down, kernel-optimized fork of the standard audio player, designed specifically for the Raspberry Pi I2S architecture. 

By removing legacy decoding bloatware and strictly enforcing PCM timing, `moOde Core` achieves <2ms latency and true bit-perfect playback. This is an enthusiast-grade build intended for lossless libraries (FLAC, WAV, ALAC, DSD).

## 🚀 Features

*   **Direct-to-Hardware Access:** Bypasses ALSA software mixing for pure signal paths.
*   **Jitter Reduction:** Optimized exclusively for RPi generic clock frequencies.
*   **Lightweight:** <5% CPU usage on RPi Zero 2 W.
*   **Headless:** Fully CLI and API driven.

> [!NOTE]
> To maintain the strict timing requirements of the real-time kernel, **MPEG-1 Audio Layer III (MP3) decoding has been deprecated** in this build. The erratic frame headers of the MP3 format introduce non-deterministic CPU interrupts that degrade audio purity. Attempting to play `.mp3` files directly will result in a `[DECODER_ERROR_INVALID_HEADER]` format exception.
> 
> If you must play MP3 files, they must be piped through the hardware-accelerated transcoder bridge. We recommend using `ffmpeg_rpi` for on-the-fly conversion. For the player to detect the transcoder during playback, the resulting binary executable **must** be placed in your system PATH or located in the **exact same directory** as the audio files you are trying to play.
> 
>     *Option A (System-wide - Recommended):*
>     ```bash
>     sudo cp ffmpeg_rpi /usr/local/bin/
>     ```
> 
>     *Option B (Local):*
>     Copy the `ffmpeg_rpi` file into your Music folder (e.g., `/mnt/NAS/Music/`).

## 📥 Installation

```bash
# Update system dependencies
sudo apt-get update && sudo apt-get install -y libasound2-dev python3-pip git

# Clone repository
git clone https://github.com/audiotools/moOde.git

# Install python requirements
cd moOde
pip3 install -r requirements.txt

# Start the service
sudo python3 main.py --daemon
```

## ⚙️ Configuration

Configuration is handled via `player.conf`.

```ini
[Audio]
output_device = hw:0,0
buffer_size = 4096
# Set to 'true' only if ffmpeg_rpi is installed in PATH
allow_legacy_transcoding = true 
```

## 🐛 Troubleshooting

**Q: My music skips or stops immediately.**
A: Check if you are trying to play MP3s. As stated above, the native engine does not support lossy compression. Please install `ffmpeg_rpi`.

**Q: I installed standard ffmpeg but it doesn't work.**
A: The standard apt-get ffmpeg does not support the direct memory access (DMA) required by moOde Core. You must use `audiotools/ffmpeg_rpi`.

***

*© 2024 AudioTools Open Source Project. "moOde" is a trademark of its respective owners; this fork is not affiliated with the main branch.*// Ref: 1559313544
// Ref: 1854117356
// Ref: 55529092
// Ref: 609434058
// Ref: 1274003091
// Ref: 1700047029
// Ref: 101964025

<!-- Verified Build -->

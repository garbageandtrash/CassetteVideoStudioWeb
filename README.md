# Cassette Video Studio Web

**Version 1.3 — experimental CVS4 self-synchronizing cassette video**

A local browser-based laboratory for recording low-resolution video as audio on ordinary cassette equipment and reconstructing it as digital video. Inspired by slow-scan television and Pixelvision-style imagery, it explores trade-offs between tape bandwidth, picture quality, recording duration and synchronization.

Related project: [Cassette Video Digital Lab](https://github.com/garbageandtrash/CassetteVideoDigitalLab).

## Features

- Video-to-stereo PCM WAV encoding and WAV-to-MP4 decoding using FFmpeg.
- AM/FM modulation, mono/RGB/YCbCr pictures, one or two video tracks and optional soundtrack.
- Spatial and temporal scanning passes, repeated scans, adjustable pixel rate and time compression.
- CVS2 legacy format, CVS3 optional FSK timing correction and CVS4 independent self-synchronizing segments.
- Live audio capture and automatic header-based configuration.
- H.264 Main, YUV 4:2:0 MP4 export, selectable 4:3 canvas, 25–100% active picture and sharp/smooth interpolation.

## Installation

Download the source ZIP and extract all files together. This is a local Python web server, not a GitHub Pages application. Keep the launcher window open.

**macOS:** Double-click Start-Mac.command. The launcher checks Python and FFmpeg and installs missing dependencies. Internet access may be needed. Review the script before approving any macOS security prompt. Executable permissions may need restoration after extraction.

**Windows:** Double-click Start-Windows.bat. The launcher checks dependencies and uses winget when needed.

**Linux:** Install Python 3 and FFmpeg/FFprobe, then create a virtual environment, install NumPy and SciPy, and run server.py.

## Quick start

1. Encode a short video using 32 × 24, 8 fps, mono, AM, one video track, spatial/temporal/repeat factors of 1, time compression 1, pixel rate 2000, soundtrack off and CVS4 with two source seconds per segment.
2. Decode the generated WAV directly first to establish a digital baseline.
3. Record the WAV into a cassette deck at normal speed, avoiding clipping.
4. Capture playback with a line-level audio interface, using stereo for two-track video.
5. Decode to MP4. Select 640 × 480 and 60% active picture for a Pixelvision-style presentation.

## Encoding controls

| Control | Effect |
| --- | --- |
| Spatial factor | Distributes pixels across interleaved spatial passes; higher values delay full reconstruction. |
| Temporal factor | Distributes frames across temporal passes, delaying chronological reconstruction. |
| Repeat scans | Records picture information repeatedly for averaging; increases tape usage. |
| Time compression | Values above 1 shorten payload duration but increase bandwidth demands. |
| Pixel rate | Baseline pixels per second per track; higher rates shorten recordings but may reduce fidelity. |
| CVS4 segment duration | Shorter segments allow more frequent synchronization but increase header overhead. |
| FSK timing correction | CVS3 timing transport, separate from CVS4. |

## Live decoding and CVS4

Select an audio input, grant browser microphone permission, start listening, then play the recording. CVS4 can acquire the next complete segment when playback begins mid-recording. Each independent segment includes CRC-protected identification and configuration information. Save captured WAV audio and decode to MP4 for full export.

## Limitations

CVS4 preview shows the last frame of completed segments rather than continuous motion. Missing segments are omitted from exports. Adaptive tape-speed correction is not yet implemented in CVS4. CRC protects metadata, not analog picture samples. Physical cassette performance and platform launchers require further testing. Live capture is limited to 30 minutes.

## Source layout

- server.py — local HTTP server and processing jobs
- index.html — browser interface
- codec.py — CVS2/CVS3 encoding, decoding and export
- cvs4.py — independent segments and synchronization
- live.py — incremental audio receiver
- Start-Mac.command and Start-Windows.bat — launchers
- README.txt — release notes

## Development status

Experimental research software. Future work includes adaptive tape-speed correction, continuous buffered playback and missing-frame concealment. No software license has been specified.

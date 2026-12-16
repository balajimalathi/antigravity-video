---
name: librosa
description: >-
  Analyze audio and music in Python with librosa for beat-synced and audio-reactive videos: BPM/tempo detection, beat timestamps, onset strength envelopes, RMS energy, harmonic-percussive separation (HPSS), mel/frequency band energy, and exporting frame-aligned JSON timelines for HyperFrames, Remotion, Three.js, or p5.js. Use when syncing cuts, camera moves, or visual parameters to audio.
---

# Librosa Audio Analysis for Video

Use Python's `librosa` to pre-compute deterministic, frame-aligned audio analysis JSON before rendering video.

## Workspace Environment

In this workspace, `.venv/Scripts/python.exe` already has `librosa`, `soundfile`, `soxr`, `numpy`, and `scipy` installed:

```powershell
.venv/Scripts/python.exe your_audio_analysis.py
```

## Core Patterns & Pitfalls

1. **Loading audio:**
   - Use `sr=22050` (default) for fast beat/spectral analysis, or `sr=None` when native sample rate matters.
   - `librosa.load(path)` converts to mono by default; pass `mono=False` for stereo channels.
2. **Tempo scalar pitfall (librosa >= 0.10):**
   - `tempo, beat_frames = librosa.beat.beat_track(y=y, sr=sr)` can return `tempo` as a 1-element NumPy array. Always unwrap it:
     ```python
     tempo_bpm = float(np.atleast_1d(tempo)[0])
     beat_times = librosa.frames_to_time(beat_frames, sr=sr)
     ```
3. **Harmonic-percussive separation (HPSS):**
   - Isolate drums/transients for crisp beat cuts (`y_perc`) and harmonic sustains (`y_harm`) for smooth camera/shader drift:
     ```python
     y_harm, y_perc = librosa.effects.hpss(y)
     ```
4. **Normalize envelopes to `[0, 1]`** (guard against zero max) so downstream renderers can drive scale, bloom, or opacity directly.

## Frame-Aligned JSON Export Template (For Deterministic Video)

Pre-bake per-frame audio features at the video's exact `fps` so frame renders stay pure functions of frame index `f` or time `t`:

```python
import json
import librosa
import numpy as np


def analyze_for_video(audio_path: str, out_json: str, fps: int = 30) -> None:
    y, sr = librosa.load(audio_path, sr=22050, mono=True)
    duration = float(librosa.get_duration(y=y, sr=sr))
    y_harm, y_perc = librosa.effects.hpss(y)

    tempo, beat_frames = librosa.beat.beat_track(y=y_perc, sr=sr)
    bpm = float(np.atleast_1d(tempo)[0])
    beat_times = librosa.frames_to_time(beat_frames, sr=sr).tolist()

    hop_length = 512
    rms = librosa.feature.rms(y=y, hop_length=hop_length)[0]
    onset_env = librosa.onset.onset_strength(y=y_perc, sr=sr, hop_length=hop_length)
    mel = librosa.feature.melspectrogram(y=y, sr=sr, n_mels=64, hop_length=hop_length)
    mel_db = librosa.power_to_db(mel, ref=np.max)

    # Low / mid / high frequency bands normalized to [0, 1]
    def norm(arr: np.ndarray) -> np.ndarray:
        lo, hi = float(arr.min()), float(arr.max())
        return (arr - lo) / (hi - lo) if hi > lo else np.zeros_like(arr)

    bass = norm(mel_db[:12].mean(axis=0))
    mids = norm(mel_db[12:36].mean(axis=0))
    highs = norm(mel_db[36:].mean(axis=0))
    rms_n = norm(rms)
    onset_n = norm(onset_env)

    src_times = librosa.frames_to_time(np.arange(len(rms_n)), sr=sr, hop_length=hop_length)
    n_video_frames = int(np.ceil(duration * fps))
    vid_times = np.arange(n_video_frames) / fps

    beat_arr = np.array(beat_times)
    frames_out = []
    for f, t in enumerate(vid_times):
        beat_hit = bool(np.any(np.abs(beat_arr - t) < (0.5 / fps)))
        frames_out.append({
            "frame": f,
            "t": round(float(t), 4),
            "rms": round(float(np.interp(t, src_times, rms_n)), 4),
            "onset": round(float(np.interp(t, src_times, onset_n)), 4),
            "bass": round(float(np.interp(t, src_times, bass)), 4),
            "mids": round(float(np.interp(t, src_times, mids)), 4),
            "highs": round(float(np.interp(t, src_times, highs)), 4),
            "beat": beat_hit,
        })

    payload = {
        "fps": fps,
        "duration": round(duration, 4),
        "bpm": round(bpm, 2),
        "beat_times": [round(float(bt), 4) for bt in beat_times],
        "frames": frames_out,
    }
    with open(out_json, "w", encoding="utf-8") as fh:
        json.dump(payload, fh, indent=2)
```

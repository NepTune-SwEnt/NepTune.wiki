# API and libraries we choosed
- **[TarsosDSP](https://github.com/JorenSix/TarsosDSP)** (open-source DSP: time-stretch, pitch-shift, onset/beat helpers), we used for the equalizer.
- **[SoundTouch](https://github.com/VinMing/soundtouch)** (C++ open-source audio processing library), we used for the pitch, audio speed.

# Media & Editing

- **Jetpack Media3**
  - `exoplayer` (playback, speed control)
  - `session` (`MediaSessionService` for background + notifications)
  - `ui` (time bar hooks if you want)
  - `transformer` (trim/concat/export, custom `AudioProcessor` for fades/crossfades)

- **Android media stack**
  - `MediaExtractor` + `MediaCodec` (optional, to decode PCM for waveform)
  - `AudioTrack` (optional low-level playback), `AudioRecord` / `MediaRecorder` (record)

- **DSP / Time-stretch (choose 1)**
  - **TarsosDSP** (open-source DSP: time-stretch, pitch-shift, onset/beat helpers)
  - **FFmpegKit** (fallback transcoding, unusual formats)
  - *(Advanced, optional)* **Oboe** (NDK low-latency audio I/O)

# UI & Waveform

- **Jetpack Compose** (+ `Canvas` for custom waveform)
- Optional Compose waveform libs (e.g., lincollincol’s **compose-audiowaveform** or karya-inc’s **Waveform**)

# AndroidX / App Fundamentals

- **Navigation**, **ViewModel**, **Lifecycle**, **Permissions** APIs

# Storage & Files

- **MediaStore** + **Storage Access Framework** (scoped storage)
- **FileProvider** (secure share URIs)
- **Media3 cache** (e.g., `SimpleCache` / `CacheDataSource.Factory`) for offline previews

# System Sharing & Links

- Android **Sharesheet** (`Intent.ACTION_SEND`)

# Background & Reliability

- **WorkManager** (uploads/exports when app isn’t foreground)
- **Kotlin Coroutines/Flow** (async, progress)

# Color Picker
- `HarmonyColorPicker` from [GoDaddy](https://github.com/godaddy/compose-color-picker) (color picker)


Notes : Be careful with the waveform handling when chopping samples, because we'll probably go from api to api 
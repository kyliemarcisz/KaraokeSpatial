# 🎤 KaraokeSpatial

> A karaoke application with spatial audio rendering — built in two editions: a native iOS app (Swift / AVAudioEngine) and a \\\*\\\*fully runnable web app\\\*\\\* (Web Audio API). Architected for forward compatibility with Apple Spatial Audio Format (ASAF).

## 🌐 Live Demo — [Open Web Demo](https://kyliemarcisz.github.io/KaraokeSpatial/)

Drop in any audio file + optional `.lrc` lyrics file. Runs in any browser, no install needed.

\---

!\[Swift](https://img.shields.io/badge/Swift-5.9+-F05138?style=flat\&logo=swift\&logoColor=white)
!\[iOS](https://img.shields.io/badge/iOS-17.0+-000000?style=flat\&logo=apple\&logoColor=white)
!\[Xcode](https://img.shields.io/badge/Xcode-15.0+-1575F9?style=flat\&logo=xcode\&logoColor=white)
!\[License](https://img.shields.io/badge/License-MIT-green?style=flat)

\---

## Overview

KaraokeSpatial is a full-featured iOS karaoke app that demonstrates professional-grade audio engineering using Apple's native audio frameworks. The app renders vocals and backing tracks in real 3D space using `AVAudioEngine`, `AVAudioEnvironmentNode`, and `CMHeadphoneMotionManager` — the same spatial rendering layer that underpins Apple's new **Apple Spatial Audio Format (ASAF)**, announced at WWDC 2025.

This project was built to explore and demonstrate:

* Real-time audio processing with `AVAudioEngine`
* Spatial audio rendering and 3D sound positioning
* Head-tracked audio via `CMHeadphoneMotionManager`
* Precise lyric synchronization using timed metadata
* Vocal isolation / pitch correction pipeline
* Professional iOS audio session management

> \\\*\\\*ASAF Compatibility Note:\\\*\\\* Apple Spatial Audio Format (ASAF) and its codec APAC are currently production/authoring tools without a public third-party developer SDK (as of iOS 17/18). This project is architecturally aligned with ASAF's rendering model — using the same `AVAudioEnvironmentNode` spatial renderer that ASAF builds upon. A migration path to native ASAF APIs is documented in \\\[`ASAF\\\_MIGRATION.md`](./docs/ASAF\\\_MIGRATION.md) and will be implemented when Apple opens the public API.

\---

## Features

* 🎵 **Karaoke Playback** — Separated vocal/instrumental track mixing with real-time volume control
* 🔊 **Spatial Audio** — 3D sound positioning using `AVAudioEnvironmentNode` and head tracking
* 🎤 **Live Microphone Input** — Real-time mic capture with reverb and spatial effects applied
* 📝 **Lyrics Sync Engine** — LRC format parser with millisecond-accurate line highlighting
* 🎚️ **Audio DSP Chain** — EQ, reverb, pitch shift, and dynamic range compression nodes
* 📱 **Head Tracking** — Adaptive audio rendering using `CMHeadphoneMotionManager` (AirPods Pro)
* 🏗️ **ASAF-Ready Architecture** — Spatial renderer layer designed for forward compatibility

\---

## Architecture

```
KaraokeSpatial/
├── App/
│   ├── KaraokeSpatialApp.swift          # App entry point
│   └── ContentView.swift                # Root SwiftUI view
│
├── Audio/
│   ├── KaraokeAudioEngine.swift         # Core AVAudioEngine wrapper
│   ├── SpatialAudioManager.swift        # 3D positioning + head tracking
│   ├── VocalMixer.swift                 # Vocal/instrumental blend control
│   ├── DSPChain.swift                   # EQ, reverb, compressor nodes
│   └── AudioSessionManager.swift        # AVAudioSession configuration
│
├── Lyrics/
│   ├── LRCParser.swift                  # LRC lyric file parser
│   ├── LyricSyncEngine.swift            # Timed lyric synchronization
│   └── Models/LyricLine.swift           # Lyric data model
│
├── UI/
│   ├── KaraokePlayerView.swift          # Main player screen
│   ├── LyricsDisplayView.swift          # Animated lyric display
│   ├── MixerControlView.swift           # Real-time audio controls
│   └── SpatialVisualizerView.swift      # 3D audio position visualizer
│
├── Models/
│   ├── Song.swift                       # Song data model
│   └── SpatialAudioConfig.swift         # Spatial rendering configuration
│
├── Resources/
│   ├── SampleSongs/                     # Demo audio files (royalty-free)
│   └── SampleLyrics/                    # Demo .lrc lyric files
│
└── docs/
    ├── ASAF\\\_MIGRATION.md                # ASAF upgrade path documentation
    └── AUDIO\\\_ARCHITECTURE.md            # Deep-dive audio system docs
```

\---

## Technical Deep Dive

### Spatial Audio Pipeline

```
Microphone Input
      │
      ▼
AVAudioInputNode
      │
      ▼
DSP Chain (EQ → Pitch → Compressor)
      │
      ▼                        ┌─ Backing Track PlayerNode
AVAudioEnvironmentNode ◄───────┤
      │                        └─ Vocal Track PlayerNode
      ▼
AVAudioOutputNode
      │
      ▼
Spatial Renderer (head-tracked via CMHeadphoneMotionManager)
      │
      ▼
AirPods Pro / Apple Headphones
```

### Why This Architecture Maps to ASAF

ASAF's core innovation is its **metadata-driven, real-time spatial renderer** built into Apple platforms. Per Apple's WWDC 2025 session:

> \\\*"The rendered audio is completely adaptive based on the object position and orientation, as well as listener position and orientation."\\\*

This app implements exactly that model:

* **Sound objects** are positioned as `AVAudio3DPoint` nodes in 3D space
* **Listener orientation** is updated in real-time from `CMHeadphoneMotionManager`
* **Acoustic adaptation** (reverb, distance attenuation) is handled by `AVAudioEnvironmentNode`

When Apple releases ASAF APIs to third-party developers, the `SpatialAudioManager` class becomes the migration boundary — everything above it stays the same.

\---

## Requirements

|Requirement|Version|
|-|-|
|iOS|17.0+|
|Xcode|15.0+|
|Swift|5.9+|
|Device (full spatial audio)|iPhone 12+ with AirPods Pro|

\---

## Setup

```bash
# Clone the repository
git clone https://github.com/kyliemarcisz/KaraokeSpatial.git
cd KaraokeSpatial

# Open in Xcode
open KaraokeSpatial.xcodeproj
```

No external dependencies. The project uses only Apple's native frameworks:

* `AVFoundation`
* `CoreMotion`
* `SwiftUI`
* `Combine`

Build and run on a physical device for spatial audio features. The simulator does not support `CMHeadphoneMotionManager`.

\---

## Adding Your Own Songs

1. Add your audio files to `Resources/SampleSongs/` — instrumental and vocal tracks as separate `.m4a` or `.wav` files
2. Create a corresponding `.lrc` lyrics file in `Resources/SampleLyrics/`
3. Register your song in `Song.swift`

### LRC Format Example

```
\\\[00:12.00] First line of lyrics
\\\[00:17.20] Second line appears here
\\\[00:21.10] Keep singing along
```

\---

## Roadmap

* \[ ] **ASAF Native Integration** — Migrate `SpatialAudioManager` to ASAF APIs when public SDK is released
* \[ ] **Song Library** — Browse and manage a local karaoke library
* \[ ] **Recording \& Export** — Record karaoke sessions with spatial mix
* \[ ] **Score System** — Pitch detection and accuracy scoring
* \[ ] **Apple Music Integration** — Stream instrumental tracks via MusicKit
* \[ ] **visionOS Port** — Full immersive karaoke experience for Apple Vision Pro

\---

## Documentation

* [`AUDIO\\\_ARCHITECTURE.md`](./docs/AUDIO_ARCHITECTURE.md) — Detailed audio system design
* [`ASAF\\\_MIGRATION.md`](./docs/ASAF_MIGRATION.md) — ASAF upgrade path when APIs go public

\---

## License

MIT License — see [`LICENSE`](./LICENSE) for details.

\---

## Author

**Kylie Marcisz**
iOS Developer | Spatial Audio Enthusiast
[GitHub](https://github.com/kyliemarcisz)


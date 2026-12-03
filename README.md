# ToneForge

**ToneForge is a local-first standalone guitar amp simulator, Neural Amp Modeler (NAM) workstation, and VST3 effects rack for Windows built for ultra-low-latency ASIO playing.**

Instead of firing up a heavy DAW and chaining paid plugins just to plug in your guitar and practice or record, ToneForge delivers a complete 10-stage studio signal chain — from YIN chromatic tuning and 4× oversampled stompboxes to native WaveNet/LSTM `.nam` neural amp loading, custom `.wav` cabinet IRs, and 64-bit VST3 plugin hosting — optimized out of the box for audio interfaces like the Focusrite Scarlett Solo (4th Gen).

---

## Why ToneForge?

- **Full DAWs add friction when you just want to play** — loading a project, arming tracks, and routing plugins takes minutes before you hear a single note.
- **Commercial amp suites lock tones behind expensive packs** — charging per amp head, pedal, or cabinet while requiring online DRM launchers.
- **Audio interface routing trips up standalone tools** — interfaces like the Focusrite Scarlett Solo put guitar on Input 2 instead of Input 1.
- **ToneForge gives you instant studio tone locally** — combining native Steinberg ASIO (<3 ms latency), Focusrite Channel 2 auto-routing, native Neural Amp Modeler (`.nam`) support, custom IRs, and VST3 hosting in one dark-studio C++/JUCE workstation.

---

## Key Features

- **Ultra-Low-Latency ASIO & Focusrite-Ready Routing** — Native Steinberg ASIO, WASAPI Exclusive, and DirectSound support with one-click Audio Setup, automatic Guitar Input 2 routing (or Auto-Detect / Mic Ch1 / Stereo Sum), and live driver/latency telemetry.
- **Native Neural Amp Modeler (NAM) & Tube Amp Engine** — Load any `.nam` WaveNet or LSTM neural amp, preamp, or pedal model via `NeuralAmpModelerCore`, or switch between built-in Clean, Crunch, and Lead tube amp voicings with a precision active 3-band biquad tone stack.
- **4× Oversampled Stompboxes & Custom Pedal Importer** — Dial in zero-latency polyphase 4× oversampled drives (TS-9, Klon Centaur, Rodent Distortion, Boss HM-2 Chainsaw, Horizon Precision Drive, Big Muff Fuzz) or load custom `.tfpedal`, `.xml`, `.wav`, and `.nam` pedal models.
- **Cabinet Simulator & Convolution IR Loader** — Pair built-in 4×12 Vintage 30, 2×12 Greenback, and 1×12 American Deluxe cabs with any 24-bit `.wav` cabinet or studio reverb impulse response.
- **64-Bit VST3 Plugin Hosting** — Insert external third-party VST3 plugins Pre-Amp or Post-Cab, open their native floating GUI window, and save plugin state directly inside ToneForge presets.
- **YIN Chromatic Tuner & Full Effects Rack** — Tune accurately with sub-sample YIN pitch detection (including Drop D and 7-string low B) and Mute-for-Tuning, plus Noise Gate, Compressor, Stereo Ping-Pong Tape Delay, Spatial Reverb, and a Master brickwall limiter.

---

## How It Works

1. **Connect & Select Driver** — Plug your guitar into your audio interface, click **AUDIO SETUP**, choose your ASIO driver (e.g. `Focusrite USB ASIO`) and 64/128-sample buffer, and pick Channel 2 (Guitar) or Auto-Detect.
2. **Tune Up** — Engage the built-in YIN Chromatic Tuner (with optional Mute for Tuning) until the green **IN TUNE** lock lights up within ±3 cents.
3. **Build Your Signal Chain** — Pick a factory preset or combine Gate, Compressor, 4× oversampled Drive, Tube Amp or `.nam` neural model, Cabinet IR, external VST3 plugin, Tape Delay, and Reverb.
4. **Save & Play** — Store custom tones as reusable presets with full VST3, NAM, and IR path persistence.

---

## Privacy & Security

- **100% Local & Offline DSP** — All audio processing, NAM neural inference, IR convolution, and VST3 hosting run strictly on your local CPU with zero internet requirement.
- **No DRM, Accounts, or Cloud Launchers** — Compiled with `JUCE_WEB_BROWSER=0` and `JUCE_USE_CURL=0`; ToneForge makes zero network calls.
- **Transparent Local Presets** — Audio preferences and user presets are saved cleanly on your machine.
- **Open Source** — Application code is licensed under GPL-3.0 (Steinberg ASIO SDK headers remain under Steinberg's license).

---

## How It Compares

| Capability | Commercial Amp Suites / DAWs | ToneForge |
|---|---|---|
| **Startup & Workflow** | Heavy DAW projects or DRM-gated launchers | Instant standalone C++/JUCE studio rack |
| **Neural & Open Formats** | Proprietary locked amp packs | Native `.nam` (NAMCore), `.wav` IRs, `.tfpedal`, and 64-bit VST3 hosting |
| **Interface Routing** | Manual channel patching every session | Built-in Focusrite Channel 2 Guitar routing + saved ASIO settings |
| **Cost & Privacy** | Paid subscriptions & online license checks | Free, open-source, 100% offline (`JUCE_USE_CURL=0`) |

---

## Factory Presets & Bundled Resources

ToneForge ships with factory presets (**Modern Metal Lead**, **Heavy Metal Rhythm**, **Classic British Crunch**, **Texas Blues Breakup**, **Ambient Dream Clean**, **Warm Jazz Chords**) plus bundled `.nam` models, cabinet `.wav` IRs, and `.tfpedal` definitions deployed to `bin/Resources/`.

## Project Structure

```text
ToneForge/
├── bin/                 # Compiled executable (ToneForge.exe) and deployed Resources/
├── build/               # CMake build cache and intermediate artifacts
├── Resources/           # App icons, bundled NAM Models/, IRs/, and Pedals/
├── scripts/             # Utility scripts (screenshot.ps1)
├── Source/              # C++ source (AudioEngine.h, MainPanel, PresetManager, Tuner)
├── ThirdParty/          # Vendor SDKs (Steinberg ASIO SDK 2.3)
├── build.ps1            # Automated build script for Windows
├── CMakeLists.txt       # Primary CMake build specification
└── README.md            # Documentation
```

## Build & Run

### Quick Build (PowerShell)

To build the Release binary in one step (auto-detects CMake & Visual Studio):

```powershell
.\build.ps1
```

Or build the Windows installer:

```powershell
.\.build-Installer.ps1
```

### Manual CMake Build

```powershell
# Configure with ASIO & JUCE
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release

# Compile Release binary
cmake --build build --config Release
```

### Executable Locations

- **`bin/ToneForge.exe`** (top-level deployment with `Resources/`)
- **`build/bin/Release/ToneForge.exe`** (standard CMake output directory)

## License

Project code is released under **GNU General Public License v3.0** ([LICENSE](LICENSE)). Steinberg ASIO SDK headers are covered by Steinberg's licensing terms.

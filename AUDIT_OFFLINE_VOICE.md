# Lexa voice cross-platform audit (2026-12-01)

Branch: `audit/offline-voice-multiplatform`
Base: `main` at `be8f5edf8bf3b21d7b438f507e1b190f3baa1e7a`

## Scope reviewed

- `src-tauri/Cargo.toml`
- `src-tauri/src/voice/{audio,ears,engine,stt,tts,mod}.rs`
- `src-tauri/src/commands.rs` and `src-tauri/src/lib.rs`
- `src/lib/api.ts`
- `src-tauri/tauri.conf.json`
- `README.md`

## Findings

### P0 — Android voice build is not implemented

The audio host abstraction in `voice/audio.rs` only defines Linux ALSA, Windows WASAPI, and macOS CoreAudio. `AudioHost::all()` and `AudioHost::default()` have no Android cfg branch. The current native voice module is compiled unconditionally. Android therefore has no supported microphone/audio backend and may fail to compile due to target-specific CPAL APIs.

### P0 — Vosk native library is not cross-platform

The repository vendors a Linux x86_64 Vosk shared library under `src-tauri/vendor/vosk`. The Rust Vosk dependency needs a native Vosk library compatible with each target. This bundled artifact cannot satisfy Windows or Android linking. A target-aware Vosk distribution/build and packaging step is required.

### P1 — Voice model path resolution is working-directory dependent

`find_vosk_model()` checks relative paths such as `models/...` and `src-tauri/models/...`. Installed Tauri apps do not guarantee the development working directory, so model discovery should use Tauri's app-data/resource directories and a user-configurable model location.

### P1 — Offline TTS is not guaranteed by the current fallback

The Linux fallback depends on an external `espeak-ng`/`espeak` executable and a Russian voice installed by the OS. Windows uses PowerShell/SAPI and availability of a Russian voice is not checked. Android has no system-TTS implementation in this Rust module. The app should report backend readiness and provide an explicit offline model/backend installation check.

### P1 — README describes a desired setup, not verified platform support

The README initially describes the project as an Omarchy/Linux prototype, then documents a voice mode without a platform support matrix. It should distinguish code present, target build status, and device-tested behavior.

### P2 — Audio capture diagnostic and recovery

Audio stream errors are currently printed from the CPAL error callback rather than sent as a user-visible voice event. The UI can remain in a listening state after a device disconnect. Add an error channel/restart policy and expose microphone permission/device failure to the UI.

### P2 — Voice command path is still a demo parser

The recognized command is routed to `parse_demo_command`, not an offline LLM/tool planner. Voice I/O can be made functional independently, but general natural-language assistant behavior is not yet implemented.

## Recommended implementation order

1. Stabilize and test desktop voice on Linux x86_64 first (CPAL capture -> 16 kHz mono -> Vosk -> command -> TTS).
2. Replace relative model paths with Tauri app-data/resource resolution; report missing model/backend clearly.
3. Add Windows target-specific Vosk native library packaging and CI build/test.
4. Implement Android audio through Android-native audio APIs (or a verified CPAL Android backend), runtime RECORD_AUDIO permission, lifecycle-safe start/stop, and Android-compatible Vosk native binaries.
5. Add per-platform offline TTS adapters: bundled/local voice model or OS engine with language/backend availability checks.
6. Add CI matrix and smoke tests for Linux, Windows, and Android; test on physical Android hardware.

## Verification limitation

This audit is based on source inspection through GitHub. No native compiler, microphone, speakers, Windows runner, or Android device was available in this audit session. Do not treat any target as passing until its build and audio smoke test are run.

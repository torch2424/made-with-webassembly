---
name: Reify
logo_url: https://reify-engine.dev/favicon.svg
website: https://reify-engine.dev/play/
source_url: https://github.com/reify-engine/reify
description: Deterministic C++23 3D game engine running a 4-universe fixed-point physics challenge directly in the browser via WebAssembly
keywords: reify game-engine cpp23 physics deterministic webassembly emscripten webgl 3d simulation wasm
---

[Reify](https://github.com/reify-engine/reify) is an open-source (`Apache-2.0 OR MIT`) deterministic C++23 3D game engine compiled to WebAssembly with Emscripten.

Its [live browser playground](https://reify-engine.dev/play/) runs four parallel physics universes simultaneously at a fixed 60 Hz tick using deterministic Q16.16 fixed-point math (`0` `libm` calls), producing bit-exact state hashes across Apple Silicon arm64, x86_64, and WASM32, with shareable URL-encoded replay links and kernel-synthesized 48 kHz contact audio.

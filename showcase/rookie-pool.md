---
name: Rookie Pool
description: Play American 8-ball and snooker with a Rust shot solver compiled to WebAssembly.
keywords: games sports billiards pool snooker physics rust webassembly babylonjs
website: https://rookie-pool.pages.dev/
source_url: https://github.com/dijedontahiri/rookie-pool
---

Rookie Pool is a vibecoded 3D cue sports game by Dijedon Tahiri. Play against the computer or share the keyboard for a local match.

![Opening break in an American 8-ball match](https://raw.githubusercontent.com/dijedontahiri/rookie-pool/a8c4c88e4aa59f38d256b8007400af5e0591a28c/docs/screenshots/rookie-pool-american-8-ball.webp)

A browser worker runs the [Rust shot solver](https://github.com/dijedontahiri/rookie-pool/tree/main/packages/sim-core) as WebAssembly. The optional Node match server loads the same module to resolve shots. Babylon.js draws the result.

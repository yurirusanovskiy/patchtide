# PatchTide

> **Status: Active Work in Progress (Early Stage / Planning & Baseline Verification)**  
> This repository currently holds the product specification, architecture & panel design, safety/provenance rules, and verified Felucca reference firmware baselines. Firmware and DSP implementation start with Milestone 1.

**PatchTide** is a standalone, open-source **wavetable synthesizer** project for the **M-VAVE SMK-37** family (Pro first, Elite as a separate verified target) and **M-VAVE FM-1** (JieLi AC791N / WL82 hardware).

It is designed around hands-on, offline sound design directly from the physical instrument — with live pad-based effect switching, on-device preset saving, a WASM-powered browser editor, and self-contained portable banks that carry their own user wavetables.

---

## Why PatchTide Exists

Hardware synthesizers based on the M-VAVE SMK-37 and FM-1 platform have capable displays, encoders, faders, and RGB pads, yet building and sharing modern wavetable sounds typically requires tethered desktop software or non-portable preset formats.

PatchTide aims to deliver a complete, self-owned instrument ecosystem:

1. **Play and sculpt sounds offline:** Start from an `Init Patch` directly on the hardware panel, shape wavetable oscillators, filters, envelopes, LFOs, and modulation routes, switch effects live on the pads, use `Compare` against saved presets, and commit changes with `Save As`.
2. **Self-contained, shareable banks:** Export and share patches or entire favorite groups in a versioned, cross-target bank format that bundles and deduplicates the user wavetables needed to reproduce every sound.
3. **Matching browser editor (same DSP in WASM):** Prepare band-limited wavetables, edit detailed modulation curves, manage libraries, preview audio via a direct WASM build of the exact firmware DSP source revision, and transfer/verify banks over wired USB MIDI.
4. **Companion cartridge release for `mvave-hub`:** Once standalone releases are verified on hardware, the same pinned source revision can also be packaged as a `.mvcart` cartridge (`core.wasm` + model-specific `.fwsc`) for [mvave-hub](https://github.com/yurirusanovskiy/mvave-hub).

---

## Target Hardware

| Target | Priority | Board Baseline |
| --- | --- | --- |
| **M-VAVE SMK-37 Pro** | First target | [Felucca SMK](https://github.com/ChanceTheMaker/felucca-smk) board support (`240×240` RGB565 display, 37 keys, 16 RGB pads, 8 encoders, 4 faders) |
| **M-VAVE FM-1** | Second target | Dedicated [Felucca FM-1](https://github.com/hugelton/Felucca) board adapter sharing the same DSP engine and patch/bank schema |
| **M-VAVE SMK-37 Elite** | Separate physical target | Added after independent hardware verification on Pro |

---

## Planned Capabilities

### Hands-On Panel Workflow (SMK-37 & FM-1)
- **Favorites (`KNOB BANK`):** 8 favorite groups on upper pads (`P1–P8`) and 8 patches per group on lower pads (`P9–P16`), referencing stored patches by stable ID without interrupting the current encoder/fader page.
- **Live FX Performance (`FX`):** Upper pads toggle effects (`Drive`, `Chorus`, `Delay`, `Reverb`, plus planned `EQ` with `Pre Drive` / `Post Drive` routing) with smooth switching and tail decay on delay/reverb bypass; lower pads open each effect's detailed controls.
- **Direct Parameter Editing (`PARA` + `K1–K8` + `F1–F4`):** Dedicated pages for `Mix`, `Osc A`, `Osc B`, `Filter`, `Env`, `LFO`, `Matrix`, and `FX`, plus switchable `Macros` and `FX Mix` fader banks with soft takeover.
- **Edit Buffer Safety:** Separate live edit buffer, `Compare` toggle, and explicit `Save As` slot selection; on-device offline persistence tested across restarts without USB.

### Wavetable DSP & Audio Engine
- Starting milestone: 4-voice wavetable oscillator with smooth frame interpolation, ADSR, filter, and LFO measured directly on SMK-37 Pro hardware.
- Planned expansion (gated by measured RAM and block-time budgets): dual oscillators (`Osc A`/`Osc B`), limited unison, dual envelopes & LFOs, modulation matrix, 4 named macros, separate Spectral Morph and phase Warp controls, and per-patch FX chain settings.
- Strict real-time audio invariants: frame-offset input events, zero allocation/locking/I/O on the audio thread, and stable public parameter IDs across releases.

### Portable Banks, USB Editor & `.vital` Import
- Cross-target, versioned bank format carrying patch metadata, macros, modulation routes, FX state/order, and content-deduplicated user wavetables.
- Wired USB MIDI for initial performance, editor sync, and verified bank read-back (with BLE MIDI planned later as an independently verified capability).
- Planned subset import for user `.vital` presets, reporting supported, approximated, or unsupported blocks before transfer.

---

## Development Milestones

Work progresses strictly through hardware-measured milestones (see [docs/plan.md](docs/plan.md)):

1. **Reproduce Felucca SMK on SMK-37 Pro:** Pin upstream commit, toolchain, and SDK; record clean build commands, output hashes, linker map, flash layout, static RAM, and baseline browser simulator.
2. **Benchmark the first wavetable oscillator on Pro:** Measure polyphony, worst-case block time, underruns, RAM, and firmware size under live display + USB MIDI load, then trial Drive/Delay pads, fader pickup, and panel mode switching.
3. **Complete on-device sound creation and bank sharing on Pro:** Build a patch from `Init Patch`, verify `Compare`, `Save As`, persistence across power cycles, USB export/import with user wavetables, and interrupted-write recovery.
4. **Verify FM-1 target and release:** Build FM-1 from the shared DSP/schema source, verify identical native banks on hardware, and prepare standalone releases plus optional `mvave-hub` `.mvcart` packaging.

---

## Repository Structure

```text
patchtide/
├── AGENTS.md                   # Contributor rules, provenance, real-time audio & device safety invariants
├── docs/
│   ├── plan.md                 # Full product design, panel mapping, DSP goals, bank format & milestones
│   └── reference-firmware.md   # Verified Felucca FM-1 / SMK-37 reference releases and SHA-256 digests
├── research/                   # Git-ignored local upstream checkouts & reference binaries
├── build/                      # Git-ignored prepared sources and intermediate build artifacts
└── dist/                       # Git-ignored release outputs
```

---

## References, Provenance & Licensing

PatchTide builds upon and studies open community work while keeping maintained code, provenance locks, and original/separately licensed assets clearly separated:

- [ChanceTheMaker/felucca-smk](https://github.com/ChanceTheMaker/felucca-smk) — SMK-37 board support and build baseline
- [hugelton/Felucca](https://github.com/hugelton/Felucca) — FM-1 board support and reference release
- [mtytel/vital](https://github.com/mtytel/vital) — reference for selected GPLv3 DSP concepts and user `.vital` preset import
- [M-VAVE OPEN (`smk37_open` / `fm1_open`)](https://open.m-vave.com/) — vendor documentation, recovery references, and SDK notices
- [SHRUB Operation Guide](https://shrub.audio/guide/) — workflow reference for physical editing, live FX, and portable wavetable banks
- [yurirusanovskiy/mvave-hub](https://github.com/yurirusanovskiy/mvave-hub) — companion cartridge host, MIDI/BLE research, and backup-first flashing platform

Releases incorporating GPLv3 code from Vital or Felucca will be distributed under **GPLv3** with matching corresponding source, pinned provenance, notices, and original or separately licensed presets and wavetables. Stock vendor firmware, radio dumps, and private device backups are kept out of public source and release packages.

This project is independent and not affiliated with or endorsed by **M-VAVE**, **JieLi**, or **Vital Audio**.

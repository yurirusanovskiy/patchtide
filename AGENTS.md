# PatchTide contributor instructions

## Scope and starting point

PatchTide owns its firmware, DSP, panel controls, browser editor, patch and bank
formats, and releases. The [project plan](docs/plan.md) records the agreed product
design and acceptance tests. Work through its milestones in order.

The first task is a reproducible Felucca SMK build for SMK-37 Pro. Record the
upstream revision, toolchain and SDK, build commands, firmware hash, linker map,
flash layout, and RAM and buffer usage. Then benchmark the first wavetable
oscillator on Pro before adding the full voice and effects chain. FM-1 gets its
own board adapter and hardware tests against the same DSP and patch schema.
Treat the SMK-37 Elite as a separate physical target. The Hub consumes a verified
standalone release as a cartridge.

## Upstream sources and hardware references

The [checked Felucca reference builds](docs/reference-firmware.md) identify the
FM-1 and SMK-37 release inputs and the locally generated packages.

- [Felucca SMK](https://github.com/ChanceTheMaker/felucca-smk) ·
  [Build instructions](https://github.com/ChanceTheMaker/felucca-smk/blob/main/BUILDING.md).
  Start here for SMK-37 Pro board support, panel input, display, audio, and USB.
- [Felucca for FM-1](https://github.com/hugelton/Felucca) ·
  [Build instructions](https://github.com/hugelton/Felucca/blob/main/BUILDING.md).
  Use its FM-1 board and build code as the second target's reference.
- [Vital](https://github.com/mtytel/vital) ·
  [Source terms](https://github.com/mtytel/vital#what-can-you-do-with-the-source) ·
  [Oscillator](https://github.com/mtytel/vital/blob/main/src/synthesis/producers/synth_oscillator.h) ·
  [Preset serialization](https://github.com/mtytel/vital/blob/main/src/common/load_save.cpp).
  Reference for selected DSP, modulation and user-preset import.
- [Official SMK37 OPEN workbench](https://open.m-vave.com/smk37-workbench) ·
  [Source and SDK](https://github.com/m-vave/smk37_open) ·
  [MIDI and Bluetooth](https://github.com/m-vave/smk37_open#midi-and-bluetooth).
  Use the vendor manuals, model-specific recovery resources and matching SDK as references.
  The OPEN kit and factory recovery images have separate distribution terms. Read
  [the vendor notices](https://github.com/m-vave/smk37_open/blob/main/THIRD_PARTY.md)
  for the exact components before taking a dependency.
- [Official M-VAVE OPEN index](https://open.m-vave.com/) ·
  [FM1 OPEN](https://github.com/m-vave/fm1_open) ·
  [SMK-37 and FM-1 board comparison](https://github.com/genkigenki/fm1-to-smk37/blob/main/docs/01-hardware.md).
- [SHRUB operation guide](https://shrub.audio/guide/).
  Product reference for panel editing, effects, and portable wavetable banks.

## MIDI and BLE work from SMKSYNTH

Study [SMKSYNTH upstream](https://github.com/4t59m4f784-creator/SMKSYNTH)
and the Hub implementation before choosing what to reuse. The relative links
below resolve with the local `mvave-hub` and `patchtide` repositories side by side.
The commit IDs identify the same material in another checkout.

- [Hub MIDI and BLE design](../mvave-hub/docs/adr/0017-smksynth-midi-recovery-and-ble.md) ·
  [Research and upstream pins](../mvave-hub/docs/research/smksynth-midi-bluetooth.md).
  The implementation and tests are in Hub commit
  `e13c41f7d9e50fbd42305916bc864a0dc5665cf6`.
- [Wired MIDI recovery patch](../mvave-hub/cores/smksynth-hub/patches/0002-upstream-midi-recovery.patch) ·
  [MIDI output tests](../mvave-hub/cores/smksynth-hub/tests/midi-output.c).
  Review USB/TRS isolation, bounded output queues, reset and panic recovery,
  and releasing held notes after a disconnect. The
  [model-specific USB MIDI descriptor patch](../mvave-hub/cores/smksynth-hub/patches/0004-usb-model-name.patch)
  is Hub commit `1afbc6d2b9286c6553bbce9baa26422544e4a574`.
- [BLE hooks](../mvave-hub/cores/smksynth-hub/patches/0003-local-ble-hooks.patch) ·
  [BLE implementation](../mvave-hub/cores/smksynth-hub/ble) ·
  [Note and sustain ownership tests](../mvave-hub/cores/smksynth-hub/tests/ble-ownership.c).
  Study per-transport note and sustain ownership, bounded ISR queues, and
  releasing BLE notes while preserving notes still held over USB. Use wired
  USB MIDI for the initial performance, editor, and bank exchange path.

The existing Hub BLE build is a local link probe. A distributable PatchTide BLE
build requires documented redistribution rights for every radio input and its
own tests on each advertised device. PatchTide plans BLE MIDI as a separate
capability after wired MIDI. [Hub BLE acceptance conditions](../mvave-hub/docs/adr/0017-smksynth-midi-recovery-and-ble.md#acceptance)

## Build and provenance

- Record upstream repository, immutable commit, authors, license, toolchain and
  asset checksums before building. Use ignored `research/` for study checkouts
  and ignored `build/` for prepared sources and build products. Keep maintained
  changes in project code or overlays against pinned inputs.
- Publish matching GPLv3 source and notices with releases that use Vital or
  Felucca. Name releases PatchTide. Use original or separately licensed patches
  and wavetables. Keep stock firmware, radio dumps and private device backups
  out of public source and release packages unless their terms explicitly permit
  redistribution.
- Add tests for changed DSP, panel, protocol or storage behavior as needed.
  Commit each completed milestone with its verification results. Use English
  for device and browser UI text.

## Device safety and audio

- Verify the exact model, hardware revision and image integrity. Preserve
  unit-specific calibration, pairing and user data and verify a recovery path
  before a write. Real-device writes require explicit authorization for the
  specific run. A device operation succeeds when the device confirms it,
  with read-back where supported.
- Record physical and WASM results independently. Test supported polyphony,
  worst block time and underruns with panel and MIDI activity. Keep the
  declared native rate and block size. Apply timestamped input events inside
  processing, keep audio free of allocation, locks, logging and I/O, and
  preserve public parameter IDs across releases.

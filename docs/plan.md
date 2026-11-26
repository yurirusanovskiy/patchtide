# PatchTide project plan

**Status** — Planned. This plan was adopted from mvave-hub commit `0d1f77deda6ead66df03c73805aef8b924e29b1b`.

## Instrument and project ownership

Start with an `Init Patch`, build a sound from the physical panel, and play it
while switching effects on the pads. Save it on the instrument, read it back
over USB, and share a patch or bank that includes its user wavetables.
The instrument plays, edits, and recalls sounds offline. The browser editor
handles detailed modulation curves, wavetable preparation, and library
management.

PatchTide owns the DSP, panel behavior,
firmware builds, editor, bank format, test fixtures, and releases. Target
SMK-37 Pro first with Felucca SMK. Build FM-1 with its own Felucca board
adapter and the same synth and preset model. Add SMK-37 Elite after testing it
as a separate target. Study SHRUB's documented workflows for physical editing
and self-contained banks. Use Felucca and selected GPLv3 Vital code for the
implementation. [Felucca SMK build](https://github.com/ChanceTheMaker/felucca-smk/blob/main/BUILDING.md) · [Felucca FM-1 build](https://github.com/hugelton/Felucca/blob/main/BUILDING.md) · [Vital source and terms](https://github.com/mtytel/vital#what-can-you-do-with-the-source) · [SHRUB guide](https://shrub.audio/guide/)

## SMK-37 panel

Pads select sounds, edit pages, and switches. Encoders edit the current
parameter page. Faders use an independent bank. Opening Favorites or pressing
an FX toggle preserves the encoder page and fader bank. Choosing an effect's
parameter page is an explicit action. These mappings are the starting point
for the first physical trial. [Physical button and pad map](https://github.com/genkigenki/fm1-to-smk37/blob/main/docs/01-hardware.md#53-buttons-18-positions-on-rows-5-and-6) · [Pinned hardware references](../../mvave-hub/docs/research/sources.md)

| Button | Upper pads P1–P8 | Lower pads P9–P16 |
| --- | --- | --- |
| `KNOB BANK` | Eight favorite groups. Selecting a group leaves the sounding patch in place. | Eight sounds in the selected group. Selecting a sound recalls it. Reopening Favorites returns to the last group. |
| `FX` | Effect toggles. Start the trial with Drive, Chorus, Delay, and Reverb in P1–P4 as those effects become available. EQ is the next candidate. | The corresponding pad opens the effect's detailed controls. |
| `PARA` | Mix, Osc A, Osc B, Filter, Env, LFO, Matrix, FX. | Page actions such as source mute, solo, and filter bypass. |

Favorite positions reference stored patches by stable ID. A patch can appear in
multiple groups. The editor can export a selected group as a self-contained
bank. The panel shows the selected group, current patch, and enabled effects.
Settle optional gestures and the remaining pad positions through playing tests.

Proposed oscillator page for K1–K8 uses Table, Position, Tune, Fine, Spectral
Mode, Spectral Amount, Warp Mode, and Warp Amount. A deliberate page change
exposes unison, phase, and stereo controls. Filter starts with Cutoff,
Resonance, Drive, and Env Amount. Matrix starts with Slot, Source,
Destination, and Amount.

`FADER BANK` cycles Macros and FX. Macros maps F1–F4 to the patch's four
named controls. FX maps them to Drive amount, Chorus Mix, Delay Mix, and
Reverb Mix. For example, P3 switches Delay, F3 changes its mix, and P11 opens
its detailed parameters. Faders use soft takeover after a patch, target, or
bank change. Evaluate a dedicated filter and envelope bank after the trial.

| Button | Proposed action |
| --- | --- |
| `<` / `>` | Previous / next patch in the active list. In Save As, select a destination slot. |
| `OCTAVE−` / `OCTAVE+` | Move the keyboard octave down / up. |
| `PATCH` | Return to Mix. Hold to open Save As. Offer Init Patch and Compare from the patch controls. |
| `ARP`, `NOTE REPEAT`, `SCALE`, `CHORD` | Toggle the corresponding playing feature when available. Hold to open its settings. |
| `GLOBE`, `BT` | Open global settings or connections and MIDI. Enable BLE once verified on hardware. |
| `SEQ`, `SEQ PLAY`, `SEQ REC` | Open the sequencer, start or stop it, and arm recording once sequencing is available. |

Test simultaneous `KNOB BANK` and `FADER BANK` presses so the two actions
cannot fire accidentally during the factory panel's Pad Bank gesture.
On FM-1, `PRESETS` selects sounds, `GLO + PRESETS` is the proposed bank
shortcut, and `HOME` exposes the same four macros. The four screen knobs
edit parameters in groups. Dedicated `EDIT`, `ENV`, `LFO`, and `FX`
buttons open their own sections. [Panel comparison](https://github.com/genkigenki/fm1-to-smk37/blob/main/docs/04-controls-mapping.md)

## DSP and playing behavior

- Start with one wavetable oscillator with smooth frame interpolation, an
  ADSR, one filter, and an LFO. Four simultaneous notes are the first hardware
  target. Then test OSC B, limited unison, two envelopes, two LFOs, a modulation
  matrix, four macros, and a live spectral mode. Harmonic Scale is the first
  candidate. Treat Spectral Morph and phase Warp as separate controls. Compare
  a filter per voice with a shared filter by ear and by block timing. Choose the
  additional sources, filters, and algorithms after measuring RAM and CPU.
  [Vital oscillator modes](https://github.com/mtytel/vital/blob/main/src/synthesis/producers/synth_oscillator.h#L93-L122)
- Separate a source's mixer mute from its processing switch when another
  oscillator uses it for FM. Mute can remove its direct sound while preserving
  modulation. Build compact, band-limited wavetables outside the instrument.
  Evaluate prepared tables for static spectral transformations and measure a
  live or interpolated path for modulation during playing.
- Test `Clean → Drive → Drive + Delay → Clean` on a sustained phrase. Smooth
  effect switches and match levels for the Drive comparison. On delay or reverb
  bypass, stop sending new signal and let the tail decay within the audio
  budget. Chorus and reverb follow as budget permits. Add EQ with `Pre Drive`
  and `Post Drive` positions and compare the same phrase in both orders.
  Explore wider FX reordering after that trial. Save effect values, enabled
  states, and chain order with the patch.
- Keep the playing edit buffer separate from stored presets. `Compare` switches
  between the saved sound and the current edit buffer while keeping the edits
  available. `Save As` commits the chosen version to an explicitly selected
  slot. Use stable parameter IDs and frame-offset events. Keep allocation,
  locks, and file, flash, or network I/O off the audio thread.

## Banks and editor

Use a versioned format shared across both targets. A portable bank carries
patches, names, authors, categories, licenses, macros, modulation routes, FX
settings, and the user tables required to reproduce the sounds. Deduplicate
tables by content. Keep personal MIDI maps and favorite-group assignments
optional. Publish the format and packer so musicians can make and exchange
banks independently.

The browser previews audio through a direct WASM build of the same DSP source
revision as the device firmware. The editor displays bank capacity and
compatibility, transfers over USB, and reads the committed data back. The
device validates size, features, and
integrity before activation. Preserve the previous confirmed bank through
disconnect or power loss. Set bank size and slot counts after measuring the
safe writable regions and recovery overhead on both boards.

Deliver device-to-editor round trips for native patches and banks first.
Import a subset of user `.vital` patches afterward. Report each supported,
approximated, or missing block before transfer, including changes in filter
routing, spectral modulation, and FX order. Release under a distinct project
name with GPLv3 corresponding source, pinned provenance, notices, and original
or separately licensed presets and tables. [Vital preset serialization](https://github.com/mtytel/vital/blob/main/src/common/load_save.cpp#L93-L151) · [Vital distribution terms](https://github.com/mtytel/vital#what-can-you-do-with-the-source)

## First build and milestones

1. **Reproduce Felucca SMK on Pro.** Pin the upstream commit, SDK and
   compiler. Record the clean build commands, output hashes, linker map,
   flash layout, static RAM, and buffer usage. Produce the native build and
   run the baseline browser simulator. This is the first task in the new
   repository and produces the baseline for later comparisons.
2. **Measure the first oscillator on Pro.** Play a held chord while modulating
   Position and Cutoff with display and USB MIDI active. Record supported
   polyphony, worst block time, underruns, RAM, and firmware size. Once the
   baseline is measured, try Drive and Delay with two temporary pads, one
   mix fader, and the Cutoff encoder. Verify fader pickup and switching among
   Favorites, FX, and Edit. Record the board revision and exact build.
3. **Complete creation and bank sharing on Pro.** Make a patch from Init,
   try Compare, save it, export it with a user table, and import it again.
   Test persistence after a restart without USB. Exercise full storage,
   invalid data, interrupted writes, and recovery. Use the measurements to
   set the feature set for the playable beta.
4. **Verify FM-1 and release.** Build the FM-1 target from the shared source
   and install the same native bank under its own verified device procedure.
   Check sound recall, panel access, timing, and recovery independently.
   Keep the working estimate of 1–2 weeks for a first prototype after the
   clean base build and 1–3 months for a playable beta with limited import.
   Revisit both after measuring Pro.

Identify the exact board and verify the backup and recovery path before the
first hardware write. Run physical writes only with explicit authorization
for that run. Report browser and physical results separately. [Device safety rules](../AGENTS.md#device-safety-and-audio)

## Hub integration

After a verified standalone release, package the same source revision as
`core.wasm` and the separate, model-specific `.fwsc` builds. Provide the
cartridge manifest, parameter IDs and panel assignments, native rate and block
size, asset hashes, source, and license records. Use the Hub's existing
`.mvcart` validation and catalog path for the release. The standalone
repository remains the source for firmware, editor, and bank releases.
[Hub cartridge model](../../mvave-hub/docs/concept.md#2-solution-the-box-and-cartridges-console--flash-drives) · [Source and distribution requirements](../../mvave-hub/docs/adr/0010-pinned-build-sources-and-distribution.md)

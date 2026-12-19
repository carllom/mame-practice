---
name: mame-practice
description: Current MAME coding practice — the modern API and idiom for each driver/device concern, plus the legacy forms still found in old code. Use when writing or modifying MAME driver or device code (src/mame, src/devices).
---

# MAME current practice

The writing companion to the **mame-review** skill. mame-review holds the rules a review applies, by ID (`C-2`, `D-6`, `L-1`) in `RULES.md`, `STYLE.md`, `SYSTEMS.md`, `DATAFILES.md` and `SUBMISSION.md` beside its own `SKILL.md`; the topics here add working snippets, the legacy forms found in old code, since-when history, and APIs mame-review doesn't cover. When a topic cites a rule ID you need the detail of, read that rule: find the skill by name (`mame-review:mame-review` when installed as a plugin, `mame-review` when copied into a skills directory) and search its files for `### <ID>`. If a cited ID isn't there, the installed copy is older than the version under **Freshness**; tell the user.

Each topic file opens with a TL;DR; read past it only for the rule you are applying.

## Policy

- **New files**: current practice throughout.
- **Existing files**: new code uses current practice wherever it can sit beside the surrounding old style. Converting existing legacy code is a separate commit, made only when the user asks.
- **Legacy forms** listed in topics are for recognizing old code; write the **Do** form.
- **Debugger side effects**: every read handler, and everything it reaches, computes its value and applies state changes only under `!machine().side_effects_disabled()` — mame-review C-1. `PORT_CUSTOM_MEMBER` and `PORT_READ_LINE_MEMBER` functions have no side effects at all, guarded or not.

## Topics

- [device-structure](topics/device-structure.md) — device class skeleton and constructors, device types, slots and card lists, driver state classes and `final` lifecycle overrides, `-validate`
- [logging](topics/logging.md) — `logmacro.h` channels, handler messages, logging from interface mixins
- [timers](topics/timers.md) — `emu_timer` allocation/arming/reset, durations and counter readback, `synchronize`, scanline `timer_device`
- [sound-streams](topics/sound-streams.md) — `device_sound_interface`, the 2025 `sound_stream_update` API, stream updates, sample rates, speakers and routing
- [address-maps](topics/address-maps.md) — map entries and handler forms, `memory_view`, banks, shares and run-time installs, `offs_t` width
- [memory-spaces](topics/memory-spaces.md) — device maps and space configs, `memory_access`, `device_rom_interface`, MMU logical spaces, wait states and contention, taps and bus snooping
- [screens](topics/screens.md) — `SCREEN`/`.set_lcd()`/`VECTOR`/`SCREEN_SVG` after the 2026 split, `set_raw` and update callbacks, vblank IRQs, beam-position events and partial updates, run-time timing and device defaults
- [interrupts-devcb](topics/interrupts-devcb.md) — declaring and binding devcb, CPU input lines without `HOLD_LINE`, acknowledge-callback vectors, input mergers and latches
- [object-finders](topics/object-finders.md) — finder members and arrays, finders in machine config and maps, outward-pointing finders and `lookup()`, self-resolving output finders, `device_resolve_objects()`
- [save-states](topics/save-states.md) — `save_item`/`STRUCT_MEMBER`/`save_pointer`, enums, what saves itself, `device_post_load`, mixins, `SAVE_UNSUPPORTED`
- [input-ports](topics/input-ports.md) — `FUNC()` port callbacks without side effects, current input types and removed flags, DIP switches and `DEF_STR` coinage, musical and natural keyboards, reading ports from code
- [scsi](topics/scsi.md) — `nscsi` buses and connectors, controllers via `set_external_device`, discrete-logic hosts, HLE targets on `nscsi_full_device`; legacy `bus/scsi` removed 2026-11
- [pci](topics/pci.md) — `pci_card_device` IDs, BARs, config space and IRQs, host bridges, `PCI_ROOT`/`"pci:DD.F"`/`PCI_SLOT` wiring; legacy PCI removed 2026-11
- [cpp-library](topics/cpp-library.md) — `<bit>`, `<numbers>`, `std::endian` and float helpers, `requires` and constants under C++20, headers `emu.h` no longer provides, text and media file I/O

## Before a PR

Run `/mame-review` (`/mame-review:mame-review` as a plugin) in a fresh session. The PR description names the AI model and version used (MAME's contributing guidelines, § Use of AI; mame-review S-1). Since `1bac0004296` (2026-12-07) those guidelines also require the description and every reply to review feedback to be the contributor's own words, in English, not LLM-generated: **don't draft them**. Instead, give the user the facts to write from: what changed, why, the side effects, and what was tested.

## Freshness

Verified through master `ad5ea3d3b31` (2026-12-19) and mame-review `68ceab7` (2026-12-09, v1.3). Where code on your branch is newer, the `src/emu` headers win.

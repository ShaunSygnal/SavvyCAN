# Multiplexed Signal Overwrite View Implementation Plan

Created: 2026-10-03
Author: shaun@sygnalauto.com
Agent: Claude Code
Status: VERIFIED
Approved: Yes
Iterations: 0
Worktree: No
Type: Feature

## Summary

**Goal:** In Overwrite Mode with Interpret Frames on, a multiplexed message shows every multiplex section decoded from the newest frame that actually carried that section, with sections older than the latest frame labelled with their age.

## Out of Scope

- Non-overwrite view, the Frame Info / Graphing / Signal Viewer windows, and the sniffer. They decode full frame history already and never use the single per-signal cached value.
- Changing the DBC data model (`DBC_SIGNAL::cachedValue` stays as is; it simply stops being read by the model).
- Restyling (dim/colour) stale sections. The Data column is a plain string, so age is shown as text.

## Approach

**Chosen:** Add a per-(ID, bus) "last frame per multiplex section" cache inside `CANFrameModel` (`canframemodel.cpp`), filled in `addFrame()` and rebuilt in `recalcOverwrite()`, and make `CANFrameModel::data()` decode older sections from those cached frames.
**Why:** The model already owns the overwrite semantics and the full `frames` history, so no DBC-layer or UI-layer change is needed. It costs one DBC message lookup per ingested frame, only while Overwrite and Interpret are both on, and some memory (one frame per distinct multiplexor-value combination per ID, capped).

## Context for Implementer

Today `data()` ([canframemodel.cpp:591](canframemodel.cpp)) handles multiplexed signals that are not in the latest frame with `sig->cachedValue`, a single mutable value on the `DBC_SIGNAL` itself that is only refreshed when that signal happens to be decoded for display. It is shared across buses and J1939 source addresses and is never refreshed for sections that are never the latest frame at paint time, so old sections show stale or zero data with no indication of age. The same `else if` branch also matches signals that ARE in the latest frame (their `multiplexParent` is non-null so the first branch skips them), so current-section signals print twice (once via `processSignalTree`, once from the cache). A "section" is the exact combination of values of all multiplexor signals in the message, so nested and extended multiplexing work without special cases. Cache keys must not hold `DBC_SIGNAL*`: DBC edits can free them. Store only frames and a value-signature, and re-evaluate with `isSignalInMessage()` at display time.

## Progress Tracking

- [x] Task 1: Write the failing multiplexed-overwrite regression test in the harness
- [x] Task 2: Per-section frame cache in `CANFrameModel` and decode older sections from it
- [x] Task 3: Document the new overwrite-mode multiplex display

## Implementation Tasks

### Task 1: Failing multiplexed-overwrite regression test

**Objective:** Add a model-level test to the existing ASan harness that builds a small multiplexed DBC, feeds alternating section frames through a standalone `CANFrameModel` in Overwrite + Interpret mode, and asserts what the Data column shows. It must fail on the current code (duplicate current-section line, stale/zero older section, no age) so Task 2 is driven by it.

**Files:**

- Modify: `test/fdtest/fdtest_main.cpp`
- Modify: `test/fdtest/fdtest.pro`

**Key Decisions / Notes:**

- New `SECTION("Multiplexed overwrite decoding")` modelled on the existing ones in `test/fdtest/fdtest_main.cpp` (uses the `CHECK` macro and `mkFrame()` helper). Update the `.pro` header comment to say the harness also covers this.
- Write a temp DBC at runtime (`BO_ 801 MuxMsg: 8 ECU`, ID 0x321 so it cannot collide with the IDs `makeFrames()` emits, with `MuxSel M : 0|8`, `TempA m0 : 8|8`, `SpeedB m1 : 8|8`, `Always : 16|8`) and load it with `DBCHandler::getReference()->loadDBCFile(path)`. Use a fresh `CANFrameModel`, not the main window's. `DBCHandler` is a process-wide singleton, so place the new SECTION last (immediately before `SECTION("DONE")`) and call `DBCHandler::getReference()->removeAllFiles()` at its end so no DBC leaks into other sections.
- Read text with `model.data(model.index(row, int(Column::Data)), Qt::DisplayRole)`; find the row by `Column::FrameId`.
- Cases: (a) mux0 (TempA=42, t=1ms) then mux1 (SpeedB=77, t=2ms) → text has `TempA: 42` once with an age marker, `SpeedB: 77` once with none, `Always` once; (b) newer mux0 TempA=43 then mux1 → shows 43 not 42; (c) same ID on bus 1 with only mux1 → no `TempA` line (no cross-bus leak); (d) frames received BEFORE the DBC is loaded / interpret is enabled still show both sections after enabling (rebuild path); (e) a section never received is omitted; (f) an RTR or error frame with the same ID (empty payload) does not replace a cached section; (g) timing: with 200k multiplexed frames already in the model, a DBC reload (rebuild) is timed and printed, must stay under 10 s even under ASan, and toggling an unrelated ID filter does not trigger a rebuild (rebuild counter or time well under the reload time).
- Run it against the unmodified model first and record the failing output.

**Definition of Done:**

- [ ] The new section compiles in the harness and, on the unmodified `canframemodel.cpp`, reports failures for cases (a) and (b) (duplicate `SpeedB`, missing/zero `TempA`)
- [ ] Verify: `cd build-fdtest && qmake ../test/fdtest/fdtest.pro && make -j$(nproc) && ASAN_OPTIONS=detect_leaks=0:halt_on_error=0 UBSAN_OPTIONS=suppressions=../test/fdtest/ubsan.supp ./fdtest 2>&1 | grep -E 'Multiplexed|FAIL|check\(s\) failed'`

### Task 2: Per-section frame cache and older-section decoding

**Objective:** Keep, per (ID, bus), the newest frame seen for each distinct multiplexor-value combination, and use those frames in `data()` to decode multiplexed signals that are not in the latest frame. Each such line is decoded only from its own section's frame and carries an age suffix relative to the latest frame; current-section signals print once.

**Files:**

- Modify: `canframemodel.h`
- Modify: `canframemodel.cpp`
- Modify: `mainwindow.cpp`

**Key Decisions / Notes:**

- New member in `canframemodel.h`: `QHash<uint64_t, QHash<QByteArray, CANFrame>> muxSectionFrames` (outer key = `frameId | bus << 29`, the same `idAugmented` as `recalcOverwrite()` at `canframemodel.cpp:375`; inner key = the multiplexor values joined as text, e.g. `"0,3"`). Add a small private helper `updateMuxSection(const CANFrame &)` and `rebuildMuxSections()`.
- Fill: call `updateMuxSection()` in the overwrite branch of `addFrame()` (`canframemodel.cpp:728`), only when `interpretFrames`. It returns early unless `frame.frameType() == QCanBusFrame::DataFrame` (same guard `data()` uses at `:569`; RTR/error frames must never become a section's newest frame), does `dbcHandler->findMessage(frame)`, returns early if `msg->multiplexorSignal == nullptr`, builds the signature from only the multiplexor signals that are active for this frame (`isMultiplexor && isSignalInMessage(frame)`, walking the active ancestor chain, so an inactive nested multiplexor's undefined bits never split one real section into several entries), and stores the frame. Cap at 256 sections per ID (`SHORTCUT:` comment: beyond the cap new sections are not tracked; raise if a 16-bit multiplexor is ever used).
- Rebuild is gated by a `muxSectionsDirty` flag, NOT run on every `recalcOverwrite()` (that runs on each ID/bus filter toggle via `setFilterState`/`setBusFilterState`, and a full DBC-aware rescan of up to 10M frames there would freeze the GUI). Set the flag in `setInterpretMode(true)`, `setOverwriteMode(true)`, and a new public `invalidateMuxSections()` that `MainWindow::DBCSettingsUpdated` (`mainwindow.cpp:1896`) calls before `sendRefresh()`. `recalcOverwrite()` runs `rebuildMuxSections()` only when the flag is set, then clears it. The rebuild ignores ID/bus filters so toggling a filter later shows data, memoizes the DBC message lookup per `idAugmented` within the pass, and is O(frames) once per DBC load / mode change. Clear the cache in `clearFrames()` (`:874`) and when overwrite mode is switched off.
- Display in `data()` replacing the `else if` at `:591`: for each multiplexed signal with `!sig->isSignalInMessage(thisFrame)`, pick the newest cached frame for this ID+bus where `sig->isSignalInMessage(f)`, decode with `processAsText(f, s)`, and append `s + "  [N ms old]"` where N = `thisFrame` timestamp minus `f` timestamp in ms (one decimal). No cached frame → omit the line. Signals in the latest frame stay on the existing `processSignalTree` path (fixes the duplicate).
- Do not use `DBC_SIGNAL::cachedValue` anymore and do not touch `dbc/dbc_classes.*`. `data()` is `const`; it only reads the cache. `addFrame` already holds `mutex`.

**Definition of Done:**

- [ ] Task 1's test passes: each section value comes from its own newest frame, the latest section prints once, older sections carry an age marker, bus 1 does not leak into bus 0, frames received before enabling Interpret/loading the DBC are decoded, RTR/error frames never replace a section, and a filter toggle does not trigger a rebuild (200k-frame timing check from Task 1 passes)
- [ ] Non-multiplexed messages and non-overwrite mode render exactly as before; the harness's existing CAN-FD checks still pass
- [ ] Verify: `cd build-fdtest && make -j$(nproc) && ASAN_OPTIONS=detect_leaks=0:halt_on_error=0 UBSAN_OPTIONS=suppressions=../test/fdtest/ubsan.supp ./fdtest; echo EXIT=$?` (exit 0, no sanitizer reports) and a release build `cd build && make -j$(nproc)` succeeds

### Task 3: Document the overwrite-mode multiplex display

**Objective:** Update the Overwrite Mode paragraph in the main screen help so users know multiplexed messages show each section from its own newest frame, with an age marker on sections older than the latest frame.

**Files:**

- Modify: `help/mainscreen.md`

**Key Decisions / Notes:**

- Extend the existing "Overwrite Mode" paragraph (`help/mainscreen.md:59`) with two sentences; do not restructure the page.

**Definition of Done:**

- [ ] `help/mainscreen.md` describes the per-section decoding and the `[N ms old]` marker, matching the strings produced in Task 2
- [ ] Verify: `grep -n "ms old" help/mainscreen.md`

## Deviations

- Task 1 (tactical): the DBC-reload rebuild case needs `CANFrameModel::invalidateMuxSections()`, which does not exist until Task 2, so it is added to `test/fdtest/fdtest_main.cpp` during Task 2 instead of Task 1; the other cases (a)-(g) are in Task 1 and fail on unmodified code as intended. The existing `processSignalTree` output has no trailing newline, so Task 2 also normalises it in `canframemodel.cpp` (signals glued onto one line are visible in the RED run); this also adds the missing line break in non-overwrite mode, a deliberate small fix to previously glued output.
- Task 2 (tactical): added the DBC-reload case (d2) to `test/fdtest/fdtest_main.cpp` as planned in the deviation above; `mainwindow.cpp` calls `invalidateMuxSections()` in `DBCSettingsUpdated`.

# Gakuran TODO List

Living list for `gakuran.lua` (v7.10.33). Check items off as they land. Anything under **Needs verification** is a hypothesis, not a fact.

---

## 1. Animation IDs still missing

| Style | Missing | Reference |
|---|---|---|
| Ryu | awakened M2 | normal M2 is `107752287503360` |
| Taijutsu | reworked awakened M2 | normal M2 is `70666956463595` |
| Bajiquan | every move | new style, nothing recorded |
| Jeet Kune Do | every move | new style, nothing recorded |
| Niko | second awakened M2 | `84076430497473` is registered, the other is unknown |

- [ ] Reworked styles — use each folder's `PrevId` attribute to fill `GakuranAnimationIdAliases`

---

## 2. Styles registered but never calibrated

Everything below sits on `DefaultReactionTime` (0.1 s). Any fight against these styles is guesswork.

- [ ] Sanda
- [ ] Judo
- [ ] Savate
- [ ] Systema
- [ ] Ryu
- [ ] Reworked Lethwei
- [ ] Reworked Capoeira
- [ ] Taekwondo
- [ ] Jason
- [ ] Scarecrow
- [ ] Tester awakened M2s (Akido, Kyokushin, Kickboxing, Slugger, Striker, Kure, Basic, Capoeira, Taekwondo, Niko, Systema, Hikaken)

---

## 3. Timing and consistency

- [ ] **Striker `EHit` registration** — `GetStrikerReactionTime` only checks the digit prefix, so `1stEHit`–`4thEHit` get the accelerating curve and land on 0.06–0.21 s. Should not be registered as parryable M1s.
- [ ] **Preset drift on pinned values** — the Experimental preset adds its deltas on top of the calibrated Boxing numbers and the Boxing seeds, and shifts Ali's M1s +10 ms because only `M2`/`M2Right` are pinned to zero.
- [ ] **Learned offsets depend on load order** — `ApplyStoredToSliders()` folds persisted offsets in at startup, then any preset apply calls `ClearLearnedOffsets` → `ResetLearned(true)`, which subtracts them and clears memory while the file stays on disk.
- [ ] **Slider precision vs frame rate** — timings stored to 1 ms, decision grid is one RenderStepped frame (16.7 ms at 60 fps). Anything below that is noise.
- [ ] **Block hold vs window** — `BlockHoldTime` clamps at 0.27 s, so raising `ParryWindow` above that leaves the tail of the window unblocked.
- [ ] **Ping smoothing** — `GetPingValue` now falls back to `Stats` and is clamped, but it still reports a raw instant sample. Half-ping is subtracted per attempt, so a jittery sample moves the window.

---

## 4. Config and profile saving

- [ ] **`stageNative` silent fallback** — depends on the `ui:GetGakuranConfig` source patch landing. If the INSui build changes, the patch is skipped without a word and saves drop to the staged-temp-file path.
- [ ] **Profile name rejections** — reserved stems (`basic`, `s config`, `con`, `nul`, `com1`…) and trailing space or dot are rejected with a message that does not say why.
- [ ] **`mergeNative` resurrects removed keys** — a setting turned off in the new profile can come back from the old one, by design, and reads as a save bug.
- [ ] **State file coverage** — selection is remembered from `GakuranConfigs/_gakuran_state.json`. Keybind changes and UI toggles still rely on the native profile write, so confirm they survive when the native file is missing.
- [ ] **Matcha extension whitelist** — the probe tries `.lua`, then `.txt`, then `.json` and reports the winner in the console. Confirm which one Matcha actually accepts and note it here.

---

## 5. Targeting behaviour

- [ ] **Strangers get parried at** — `TargetCharacters` is the nearest 1–3 players inside 20 studs with no "is this attack aimed at me" check (`TargetFacingYou` defaults off). Constant `PARRY_ANIM_FAILED` in busy servers, and it looks like mistiming.
- [ ] **Manual play guidance** — Auto Parry and Auto Dodge both default on. Manual parry requires turning both off.

---

## 6. Needs verification

- [ ] **First-observation latency** — the 150 ms `_failedTracks` backoff may push first reads past the parry window. The only log so far was strangers mid-combo in a 30-player server, so the sample does not prove it. Needs a clean 1v1.
- [ ] **`Loop detected` spam** — fires when `TimePosition` goes backwards, usually node-address reuse. Each one rebuilds the window and can re-press. Unmeasured impact.
- [ ] **`Speed = 0.0000` tracks** — several `EHit` rows report zero speed and zero time and are still treated as live.

**Clean test protocol:** 1v1, `MultiTarget` off, `Auto Target Nearest` off, press `X` on the actual opponent, nobody else within 20 studs, Record Test Logs on, ten exchanges. Then read `Track/Speed` on first sight and the `Outcome` mix.

---

## 7. Tooling and diagnostics

- [ ] **Diagnostics are off by default and silent** — with both *Record Test Logs* and *Timing Learner* off, `ShouldRecord` returns false and the copy button produces nothing. Users hit it and get an empty report.
- [ ] **Excluded from recording** — Wing Chun M2 counter and every `ParryFunction` move (CQC M2, Boxing M2) never produce rows, so complaints about those have no data.
- [ ] **`gakuran-id-dump.lua`** — reads style / move / id plus `Placeholder`, `Private`, `SourceEnabled`, `PrevId`. Extend to emit the alias table once `PrevId` semantics are confirmed.

---

## 8. Cleanup

- [ ] `UpdateSliders` is defined and never called.
- [ ] `onLocalAnimationAdded` still carries commented-out blocks around the removed stun branch.
- [ ] Confirm no other duplicate `local` declarations remain on one line.

---

## Done

- [x] v7.10.30 — offsets resolver rewritten (versioned mirror + cache + degraded boot), startup no longer aborted by a missing offsets table
- [x] v7.10.30 — local M1s no longer push the parry state machine into `STUNNED`
- [x] v7.10.30 — autoplay receptor map cleared on refresh
- [x] v7.10.30 — dead registry reassignment removed, `UpdateSliders` parameter dropped
- [x] v7.10.31 — Sanda, Judo, Savate registered; their idle IDs ignored
- [x] v7.10.31 — `gakuran-id-dump.lua` added
- [x] v7.10.32 — Sanda's two M2 IDs merged into one slider and one learning key (`SharedTiming`)
- [x] v7.10.32 — `ParryWindow` is 0.2 in both code and slider
- [x] v7.10.32 — `GetPingValue` no longer depends on an undefined executor global; falls back to `Stats` and is clamped
- [x] v7.10.32 — profile and learned writes verify through a newline/BOM-normalising compare
- [x] v7.10.32 — selected config persists in `_gakuran_state.json` and is restored on load
- [x] v7.10.33 — transaction marker, journal stage and learned backups use `.json`; `.ready`/`.next`/`.previous`/`.safe` were rejected by Matcha with `matcha-461: file extension not allowed`, which is what broke every save
- [x] v7.10.33 — profile extension is probed at runtime (`.lua` → `.txt` → `.json`) instead of assumed
- [x] v7.10.33 — `ScanConfigNames` ignores `_gakuran_state`, `offsets_cache` and any name starting with `_`

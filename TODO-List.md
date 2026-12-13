# Gakuran TODO List

Living list for `gakuran.lua` (v7.10.38). Check items off as they land. Anything under **Needs verification** is a hypothesis, not a fact.

---

## 1. Animation IDs still missing

| Style | Missing | Reference |
|---|---|---|
| Ryu | awakened M2 | normal M2 is `107752287503360` |
| Taijutsu | reworked awakened M2 | normal M2 is `70666956463595` |
| Jeet Kune Do | every move | new style, nothing recorded |
| Niko | second awakened M2 | `84076430497473` is registered, the other is unknown |

- [ ] If an idle ID ever shows up inside GameConfig (someone pastes a stance into a style block), ignore it - unregistered ids cannot trigger anything on their own
- [ ] Reworked styles - use each folder's `PrevId` attribute to fill `GakuranAnimationIdAliases`

---

## 2. Styles registered but never calibrated

Everything below sits on `DefaultReactionTime` (0.1 s). Any fight against these styles is guesswork.

- [ ] Sanda
- [ ] Judo
- [ ] Savate
- [ ] Bajiquan
- [ ] Systema
- [ ] Ryu
- [ ] Reworked Lethwei
- [ ] Reworked Capoeira
- [ ] Taekwondo
- [ ] Jason
- [ ] Scarecrow
- [ ] Niko crit variants
- [ ] Tester awakened M2s (Akido, Kyokushin, Kickboxing, Slugger, Striker, Kure, Basic, Capoeira, Taekwondo, Niko, Systema, Hikaken)

---

## 3. Timing and consistency

- [ ] **Preset drift on pinned values** - the Experimental preset adds its deltas on top of the calibrated Boxing numbers and the Boxing seeds, and shifts Ali's M1s +10 ms because only `M2`/`M2Right` are pinned to zero.
- [ ] **Learned offsets depend on load order** - `ApplyStoredToSliders()` folds persisted offsets in at startup, then any preset apply calls `ClearLearnedOffsets` -> `ResetLearned(true)`, which subtracts them and clears memory while the file stays on disk. Visible in every startup log as `[LEARNING] runtime offsets cleared for preset`.
- [ ] **Slider precision vs frame rate** - timings stored to 1 ms, decision grid is one RenderStepped frame (16.7 ms at 60 fps). Anything below that is noise.
- [ ] **Block hold vs window** - `BlockHoldTime` clamps at 0.27 s, so raising `ParryWindow` above that leaves the tail of the window unblocked.
- [ ] **Ping smoothing** - `GetPingValue` now falls back to `Stats` and is clamped, but it still reports a raw instant sample. Half-ping is subtracted per attempt, so a jittery sample moves the window.
- [ ] **Window is not scaled by playback speed** - `UpdateAnimationRegistry` places the start correctly using `TimePosition / Speed`, but `CalculateParryTiming` adds the preset reaction time unscaled. At the speeds already logged (0.69 to 1.67) that is a 50-90 ms error, which is what makes perfect parries inconsistent while blocks still land. Biggest single item on this list.

---

## 4. Style perks that change animation speed

States that make an attack play faster break every fixed `ReactionTime`, because the impact frame arrives earlier in real time while the stored timing stays put.

**Niko - "Advance"** *(listed as Neko originally, corrected)*
- [ ] Confirm the trigger: described as reaching **35%** (HP? meter? state text?), and confirm it lasts **12 s**
- [ ] Confirm the speed change: **M1s roughly 30% faster** while Advance is active
- [ ] Confirm the extension: each **crit that lands adds +3 s** to the timer
- [ ] Record Niko M1 timings **inside** Advance as a separate set, or derive a multiplier - a single set cannot cover both states
- [ ] Niko crit variants are registered (Redirect Crit, Dodge Crit x2) but uncalibrated and set Heavy = true, so Auto Dodge treats them as heavies. Confirm whether they should be parried instead.

**Jin - post-parry crit speed**
- [ ] Confirm which animation speeds up: the crit animation itself, not the cooldown
- [ ] Confirm whether it is only after **your** successful parry, or after any parry in the exchange
- [ ] Timings captured outside that state will land late once it activates

**Unknown perks**
- [ ] List any other style that changes animation speed, attack rate, or adds a window-modifying state, so they can be tracked here

**How the tracker currently copes**
`UpdateAnimationRegistry` estimates the animation start as `now - (TimePosition / Speed) - ConstLatency`, so a changed `AnimationTrack.Speed` **is** partially compensated. What is not compensated is the reaction time itself: the parry window is a fixed real-time offset from that start, so on a 30% faster animation the window lands after the impact instead of on it.

**Ideas to test, not implemented**
- [ ] Scale the window by observed playback speed (measure the window in track time rather than real time)
- [ ] Detect a speed delta on a live track and re-derive `BlockStart`/`BlockExpire` from it
- [ ] Per-style speed multiplier slider, so Niko-in-Advance can be tuned without touching the base timing
- [ ] If the game exposes Advance as an attribute or UI object, gate a stance flag on it

---

## 5. Config and profile saving

- [ ] **`stageNative` silent fallback** - depends on the `ui:GetGakuranConfig` source patch landing. If the INSui build changes, the patch is skipped without a word and saves drop to the staged-temp-file path.
- [ ] **Profile name rejections** - reserved stems (`basic`, `s config`, `con`, `nul`, `com1`...) and trailing space or dot are rejected with a message that does not say why.
- [ ] **`mergeNative` resurrects removed keys** - a setting turned off in the new profile can come back from the old one, by design, and reads as a save bug.
- [ ] **State file coverage** - selection is remembered from `GakuranConfigs/_gakuran_state.json`. Keybind changes and UI toggles still rely on the native profile write, so confirm they survive when the native file is missing.

---

## 6. Targeting behaviour

- [ ] **Parry range is narrower than the target pool** - `MaxCycleRange` picks targets within 20 studs, `AutoParryRange` executes at 10, and the distance gate sits *after* the registry update. Result: a target between 10 and 20 studs produces `Loop detected` noise and zero parry attempts, with no line explaining why. Either widen the range or log the skip.
- [ ] **Strangers get parried at** - the pool is the nearest 1-3 players inside 20 studs with no "is this attack aimed at me" check (`TargetFacingYou` defaults off), so unrelated fights can trigger attempts once they are inside 10 studs.
- [ ] **Manual play guidance** - Auto Parry and Auto Dodge both default on. Manual parry requires turning both off.

---

## 7. Needs verification

- [ ] **`Loop detected` spam** - fires when `TimePosition` goes backwards, usually node-address reuse. Each one rebuilds the window and can re-press. Seen four times in two minutes while standing still, so it also fires on strangers' animations entering the pool. Impact unmeasured.
- [ ] **`Speed = 0.0000` tracks** - several `EHit` rows report zero speed and zero time and are still treated as live.
- [ ] **Clean 1v1 numbers** - the run itself was confirmed good; the pasted rows are still wanted so `Track/Speed` on first sight and the `Outcome` mix can be read rather than described.

**Clean test protocol:** 1v1, `MultiTarget` off, `Auto Target Nearest` off, press `X` on the actual opponent, nobody else within 20 studs, Record Test Logs on, ten exchanges. Then read `Track/Speed` on first sight and the `Outcome` mix.

---

## 8. Tooling and diagnostics

- [ ] **Silent skips** - a window that is built but dropped by range, facing, `Processed` or probability produces no console line. Add one, or the only visible heartbeat is `Loop detected`.
- [ ] **Diagnostics are off by default and silent** - with both *Record Test Logs* and *Timing Learner* off, `ShouldRecord` returns false and the copy button produces nothing. Users hit it and get an empty report.
- [ ] **Excluded from recording** - Wing Chun M2 counter and every `ParryFunction` move (CQC M2, Boxing M2) never produce rows, so complaints about those have no data.
- [ ] **`gakuran-id-dump.lua`** - reads style / move / id plus `Placeholder`, `Private`, `SourceEnabled`, `PrevId`. Extend to emit the alias table once `PrevId` semantics are confirmed.

---

## 9. Cleanup

- [ ] `UpdateSliders` is defined and never called.
- [ ] `onLocalAnimationAdded` still carries commented-out blocks around the removed stun branch.
- [ ] Confirm no other duplicate `local` declarations remain on one line.

---

## Done

- [x] v7.10.30 - offsets resolver rewritten (versioned mirror + cache + degraded boot), startup no longer aborted by a missing offsets table
- [x] v7.10.30 - local M1s no longer push the parry state machine into `STUNNED`
- [x] v7.10.30 - autoplay receptor map cleared on refresh
- [x] v7.10.30 - dead registry reassignment removed, `UpdateSliders` parameter dropped
- [x] v7.10.31 - Sanda, Judo, Savate registered; their idle IDs ignored
- [x] v7.10.31 - `gakuran-id-dump.lua` added
- [x] v7.10.32 - Sanda's two M2 IDs merged into one slider and one learning key (`SharedTiming`)
- [x] v7.10.32 - `ParryWindow` is 0.2 in both code and slider
- [x] v7.10.32 - `GetPingValue` no longer depends on an undefined executor global; falls back to `Stats` and is clamped
- [x] v7.10.32 - profile and learned writes verify through a newline/BOM-normalising compare
- [x] v7.10.32 - selected config persists in `_gakuran_state.json` and is restored on load
- [x] v7.10.33 - transaction marker, journal stage and learned backups use `.json`; `.ready`/`.next`/`.previous`/`.safe` were rejected by Matcha with `matcha-461: file extension not allowed`, which is what broke every save
- [x] v7.10.33 - profile extension is probed at runtime (`.lua` -> `.txt` -> `.json`) instead of assumed
- [x] v7.10.33 - `ScanConfigNames` ignores `_gakuran_state`, `offsets_cache` and any name starting with `_`
- [x] v7.10.34 - Striker `EHit` ids no longer register as parryable M1s (Striker now reports 5 live animations, not 9)
- [x] v7.10.35 - Niko `Redirect Crit` and both `Dodge Crit` ids registered, Dodge Crit shares one slider
- [x] v7.10.36 - every `styleSection:Label` removed from style sections
- [x] v7.10.37 - Niko M2 ids merged into one slider and one learning key
- [x] v7.10.38 - Bajiquan registered (5 ids), provisional

### Tested on v7.10.33

- [x] Matcha accepts `.lua` - no `saving profiles as ...` line at load
- [x] Config round-trip - sliders return after load
- [x] Auto-open - the last saved config is restored on the next launch
- [x] `Could not verify saved learning` is gone
- [x] Manual parry is clean with Auto Parry and Auto Dodge off - no script input, no state transitions
- [x] 55 ignored animation IDs, three Sanda/Judo/Savate idles included

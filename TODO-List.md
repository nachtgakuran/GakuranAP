# Gakuran TODO List

Living list for `gakuran.lua` (v7.10.31). Check items off as they land. Anything under **Needs verification** is a hypothesis, not a fact.

---

## 1. Animation IDs still missing

| Style | Missing | Reference |
|---|---|---|
| Ryu | awakened M2 | normal M2 is `107752287503360` |
| Taijutsu | reworked awakened M2 | normal M2 is `70666956463595` |
| Bajiquan | every move | new style, nothing recorded |
| Jeet Kune Do | every move | new style, nothing recorded |
| Niko | second awakened M2 | `84076430497473` is registered, the other is unknown |

- [ ] Sanda — confirm which of `77631049095693` / `106017864776590` is the real M2 and which is the variant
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
- [ ] **`ParryWindow` mismatch** — 0.2 in code, slider declares 0.3, then gets overwritten back to 0.2.
- [ ] **`GetPingValue` dependency** — executor global, never defined in the script, `esp_utility.lua` or upstream. Called raw in `CalculateParryTiming`, `pcall`ed elsewhere. Returns 0 silently when unavailable, which shifts every attempt by half-ping.
- [ ] **Slider precision vs frame rate** — timings stored to 1 ms, decision grid is one RenderStepped frame (16.7 ms at 60 fps). Anything below that is noise.
- [ ] **Block hold vs window** — `BlockHoldTime` clamps at 0.27 s, so raising `ParryWindow` above that leaves the tail of the window unblocked.

---

## 4. Config and profile saving

- [ ] **`writeVerified` byte comparison** — re-reads the file and compares bytes exactly. Any executor that normalises newlines or adds a BOM makes every portable save fail with "A profile file could not be written and verified". Native JSON survives because it is one line.
- [ ] **`stageNative` silent fallback** — depends on the `ui:GetGakuranConfig` source patch landing. If the INSui build changes, the patch is skipped without a word and saves drop to the staged-temp-file path.
- [ ] **Learned file write failure** — `[Gakuran settings] Could not verify saved learning` on a real client. Same verification class as above; learned values can differ between sessions.
- [ ] **Profile name rejections** — reserved stems (`basic`, `s config`, `con`, `nul`, `com1`…) and trailing space or dot are rejected with a message that does not say why.
- [ ] **`mergeNative` resurrects removed keys** — a setting turned off in the new profile can come back from the old one, by design, and reads as a save bug.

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
- [ ] Duplicate `local` declarations jammed on one line in the UI section were split; confirm no others remain.

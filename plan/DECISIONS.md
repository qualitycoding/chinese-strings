# Decisions (D-###) — DRAFT, provisional until research saturation (Phase 1 end)

| ID | Decision | Basis | Status |
|---|---|---|---|
| D-001 | Pin JUCE **9.0.3** (exact tag via FetchContent `GIT_TAG 9.0.3`). Rule: if a JUCE-9-specific defect blocks the build or pluginval on any CI OS and no 9.0.x patch fixes it within the step's retry policy, switch to 8.0.15, log in DEVIATIONS.md, continue. Supersedes the "8.0.x" detail of A-005 (intent — pinned JUCE, AGPLv3 — unchanged). | C-001..C-004, C-038, S-01, S-02 | provisional |
| D-002 | Own source Apache-2.0; distributed binaries under AGPLv3. `NOTICE` lists: JUCE (AGPLv3), VST3 SDK (MIT), tuning-library (MIT), Catch2 (BSL-1.0), yehudafx26 (MIT, only if code is ported). pluginval (GPLv3) is CI tooling only, never distributed. | C-002, C-005, C-007, C-036, C-043 | provisional |
| D-003 | **Retained (19):** huqin — erhu*, yehu*, gaohu, zhonghu, banhu (yehu-body), jinghu, sihu, matouqin; plucked lutes — pipa*, liuqin, yueqin*, xiaoruan, zhongruan*, daruan*, sanxian (shamisen analogy); zithers/harp — guzheng*, guqin*, konghou (harp analogy); struck — yangqin*. (* = measured-model basis; others are analogy models parameterised from the starred instrument of the same family plus organology.) **Dropped:** gehu, diyingehu, zhuihu, qinqin, leiqin, rawap, dutar, satar, dombra, se, zhu, yazheng — insufficient Tier 1/2 data (C-044); may be re-added by a future plan. **Delivery is staged by family** (bowed → plucked → zithers/harp → struck) with gate G-003x after each family. | A-002, C-008..C-049 | provisional |
| D-004 | Synthesis architecture: digital-waveguide strings with allpass dispersion and fractional-delay tuning; bowed = passive elasto-plastic bow junction; plucked = plectrum/nail contact excitation; yangqin = nonlinear hammer contact; bridge/body = modal bank from cited parameters; radiation = parallel 2nd-order IIR sections. No FD string solvers in the real-time path. | C-010, C-027, C-030, C-035, C-037 | provisional |
| D-005 | DSP core is a JUCE-free C++20 static library (`cs_core`) tested with Catch2 v3.16.0 via CTest; the plugin layer links JUCE. | C-024, S-01 | provisional |
| D-006 | Plugin validation: pluginval v1.0.4 release binary, `--strictness-level 10 --random-seed 42`, under `xvfb-run -a` on Linux. | C-006, C-038, S-02 | provisional |
| D-007 | Only CC BY (or more permissive) recordings may produce committed fixtures; CC BY-NC/ND datasets are never downloaded by tests or committed. | C-020, C-021 | provisional |
| D-010 | Scala import via surge-synthesizer/tuning-library pinned to commit 48422e2f014fcda8dd5d1a4678bb2674faf3bb3e, wrapped by a size-limited loader (max 64 KiB file, max 1024 notes) with a libFuzzer target. | C-042, C-043 | provisional |
| D-011 | Tunings, string counts and fret maps are data tables (`data/instruments/*.json`) with a cited default per entry and user override. | C-014, C-031, C-039 | provisional |
| D-008 | Performance test (CI runs label `perf` with `ctest --repeat until-pass:3` to absorb shared-runner noise; declared in the plan before implementation starts): render 10 s of the heaviest retained instrument with 16 voices (free polyphony) at 48 kHz / 128-sample blocks, Release build; report `normalised_load = (render_s/10)/calibration_s` using the fixed calibration loop of S-05; CI threshold = 0.45 (≈ 25 % core on the S-05 sandbox scale, where calibration_s≈0.55 s). Absolute check on the A-012 reference laptop happens at gate G-003d. | A-012, C-054 | provisional |
| D-009 | RT-safety: test binary overrides global operator new/delete; audio-render tests assert zero allocations inside the guarded render region; a negative-control test asserts the detector fires. | C-055 | provisional |
| D-012 | CI matrix: `ubuntu-24.04` (build, unit, pluginval 10 under xvfb, fuzz 300 s), `tsan` (ubuntu-24.04, GCC, `-fsanitize=thread`, `CS_BUILD_PLUGIN=OFF`, runs `cs_tests "T-044*"` with `TSAN_OPTIONS=halt_on_error=1`; any report fails), `windows-2025` (build, unit, pluginval 10), `macos-26` (universal build, unit, pluginval 10 + `auval`), `macos-26-intel` (pluginval on x86_64 slice). CMake 4.4.3 + Ninja from PyPI on all; Windows uses the VS developer environment. | C-051, C-052 | provisional |
| D-013 | UI art: instrument illustrations drawn programmatically (JUCE `Path`/`Graphics`) from dimension tables in `data/instruments/*.json`; no photos, no generative-AI imagery, no third-party artwork. | A-008, C-050 | provisional |
| D-012a | Windows CI generator: `cmake -G "Visual Studio 18 2026" -A x64` with CMake 4.4.3 (PyPI). macOS/Linux: `-G Ninja`. Rule: if configure reports the VS 18 generator unavailable, fall back to `-G "Visual Studio 17 2022" -A x64` if present, else halt with BLOCKED.md. | C-051, C-058 | provisional |
| D-012b | macOS AU validation: copy `.component` to `~/Library/Audio/Plug-Ins/Components`, `killall -9 AudioComponentRegistrar || true`, `auval -strict -v aumu Cs01 Qcod`; non-zero exit fails the job. | C-061 | provisional |
| D-014 | Dependency vulnerability scan: `tools/osv_check.py` POSTs the pinned commit SHAs in `deps.lock.json` to `https://api.osv.dev/v1/querybatch`; any returned vulnerability id fails CI and the implementer halts with BLOCKED.md (security per default rule). Network failure → retry 3× with backoff, then mark the job failed (never silently pass). | C-059, C-060 | provisional |
| D-015 | MPE: implemented with juce::MPEInstrument zone handling inside the engine; automated MPE tests drive the processor in-process with MIDI buffers (host-independent). VST3 MPE behaviour depends on the host (C-056); it is checked at gate G-004 in Reaper and, if unsupported, documented as a known limitation (Medium), not a failure. | C-056, A-007 | provisional |
| D-016 | Plugin state: AudioProcessorValueTreeState → XML via copyXmlToBinary with root attribute `schema="cs-state"` and integer `version`; loader rejects unknown schema, clamps every parameter to its range, ignores unknown children; a libFuzzer target feeds arbitrary bytes to setStateInformation. | C-057, A-013 | provisional |
| D-004a | Bowed DWG passivity conditions enforced by tests: friction coefficient R_b(v) >= 0 everywhere; all loss/reflection filters |H(e^jw)| <= 1 on a 4096-point grid; dispersion and fractional-delay allpasses |a| < 1; with bow velocity 0 the total delay-line energy is non-increasing block to block. | C-062 | provisional |
| D-017 | Technique set (keyswitch + CC), per family. Bowed: legato/détaché bow changes, vibrato (rate/depth CCs), portamento slides (huayin), pizzicato, harmonics. Plucked lutes: single pluck, tremolo (lunzhi for pipa; rapid alternate picking for others), bends/push-pull, harmonics, muted (damped). Zithers: pluck, glissando (guazou), left-hand press-bend and vibrato on the bridge-left side (chanyin, shanghua/xiahua), harmonics (fanyin for guqin), stopped slides (guqin anyin/zou), tremolo (yaozhi). Konghou: pluck, press-bend/vibrato on per-string bridges, glissando, harmonics. Yangqin: single strike, roll (lunyin), damped strike. | C-021, C-048, C-066, A-007 | provisional |
| D-018 | Instrument catalogue is generated at build time by `tools/gen_instruments.py` (Python 3 stdlib only) from `data/instruments/*.json` into `${CMAKE_BINARY_DIR}/generated/InstrumentTables.cpp`; cs_core has no third-party runtime dependency. | D-005 | provisional |
| D-019 | Instrument data rules and per-instrument rows: `plan/INSTRUMENT_DATA.md` (cited values vs design defaults "DD"; DD values are tuned only at listening gates and logged). | C-012..C-066, S-07 | provisional |
| D-020 | Public interfaces = headers under `core/include/cs/` and `plugin/core/include/cs/` as committed at freeze (Errors.h, Instruments.h, Dsp.h, Tuning.h, Fingering.h, Engine.h, StateCodec.h). Pitch-bend normalisation: (v - 8192) / 8192 x range semitones (v in 0..16383). Parameter table in Engine.h comments. Signatures may not change without TEST_CHALLENGE.md. | Phase 2B.1 | frozen at 2E |
| D-021 | Fingering rule for the UI (Fingering.h comment): bowed/lutes highest string with open <= target; zithers/harp/yangqin nearest open string; stop = 1 - open/target. | A-008 | frozen at 2E |
| D-022 | Note-off = player damping: every voice reaches -60 dB within 1.0 s of note-off (bowed: bow lifted + finger damping; plucked/zither/yangqin: hand mute). Bowed legato glide default 60 ms. | T-030, T-034 | provisional |
| D-023 | Host-visible parameter IDs are the `paramKey` strings plus "instrument" and "mpe"; they are never renamed or removed; new parameters are only appended (APVTS versionHint 1). | R-009 | provisional |
| D-024 | The plugin processor uses only `cs::EngineHost` (core/include/cs/EngineHost.h): instrument switches are built on a control thread and published to the audio thread by an atomic pointer swap at a block boundary; retired engines are freed by `collectGarbage()` on the message thread (timer, 1 Hz); `voiceSnapshot` is a double-buffered, atomically indexed copy written by `render`. `render` sets flush-to-zero/denormals-are-zero for its duration (x86 MXCSR bits 15 and 6; arm64 FPCR FZ bit 24) and restores the previous state. | R-005, R-007, R-008 | provisional |
| D-010a | Scala loader validation beyond tuning-library: reject ratios with numerator<=0 or denominator<=0, note count < 1, non-finite cents, any byte sequence that makes tuning-library throw; never propagate exceptions (catch all, return nullopt). | T-052 | provisional |

## Decision rules (§3.2) — if → then
| ID | If | Then |
|---|---|---|
| DR-01 | A setup/dependency command fails (apt, pip, FetchContent) | Retry 3× with 30 s, 60 s, 120 s backoff. If a pinned SHA/version is unavailable upstream → halt, BLOCKED.md (never substitute a different version). |
| DR-02 | A frozen test still fails after the step's retry budget, or the implementer believes a frozen test/anchor is invalid | Do not edit tests, fixtures, tolerances or the manifest. Write TEST_CHALLENGE.md (test ID, evidence, proposed fix) and halt; the protocol is re-run from Phase 0 by the planner. |
| DR-03 | T-080 normalised load > 0.45 | In order, re-testing after each: (1) profile and remove per-sample branches/virtual calls in the voice loop; (2) process body/radiation filters once per block-mix rather than per voice where the body is shared; (3) reduce DD body modes of the heaviest instrument to the 8 highest-gain modes (DR-10 log); (4) dispersion sections 4 → 2 only if T-021 still passes. Still failing → BLOCKED.md. |
| DR-04 | tools/osv_check.py reports a vulnerability | Halt, BLOCKED.md with the OSV IDs (security; never suppress). |
| DR-05 | pluginval fails at strictness 10 | Fix the plugin. If the identical failure reproduces with JUCE's own example plugin (AudioPluginDemo) built at the same pin → TEST_CHALLENGE.md (never lower strictness). |
| DR-06 | A JUCE-9-specific defect blocks build or pluginval | D-001 fallback: switch pins to 8.0.15 in CMakeLists.txt and deps.lock.json, log in DEVIATIONS.md, rerun S-001 checks; JUCE 8 API differences are fixed in plugin code only. |
| DR-07 | Windows configure cannot find "Visual Studio 18 2026" | D-012a fallback to "Visual Studio 17 2022"; else BLOCKED.md. |
| DR-08 | auval fails | auval.sh retries once after ad-hoc codesign; still failing → fix AU-specific code; if failure reproduces with JUCE's example plugin → TEST_CHALLENGE.md. |
| DR-09 | A G-003x response is `proceed-with-changes` | Apply exactly the listed DD changes (DR-10), re-render that gate's bundle, rerun the full suite, re-open the same gate once. A second `proceed-with-changes` on the same gate is applied and then treated as `proceed`. |
| DR-10 | Any change to a DD value (DD rows in data/instruments/*.json, or DD constants named in plan/PLAN.md steps) | Allowed only for DD-marked values, only on a gate response or DR-03; append to DEVIATIONS.md: file, field, old, new, reason, gate/DR id. Cited values are never changed (→ DR-02). |
| DR-11 | GitHub-hosted runner label unavailable (image deprecated) | Use the newest label of the same OS family listed in actions/runner-images, log in DEVIATIONS.md. |
| DR-12 | A frozen test passes locally but fails only on one CI OS | Treat as a product defect on that OS (fix code). If caused by a compiler/runtime difference in test support numerics → TEST_CHALLENGE.md. |
| DR-13 | Disk/RAM exhaustion during build (e.g. 1-vCPU/3 GB sandbox) | Build with `-j1`, delete `build*/` and rebuild; if still exhausted, move the step to CI-only execution and record in DEVIATIONS.md. |

**Default rule (verbatim from protocol §3.2):** Choose the most reversible option that does not expand scope, log it in `DEVIATIONS.md` with rationale, and continue — **unless** it touches frozen tests, security, data integrity, a public interface, research integrity, or (upward) a statement's evidence class, in which case halt and write `BLOCKED.md`.
- **D-025** — Blind listening protocol amendment for G-003a–d: `audio =
  true`; common blind settings frozen (12 onset pairs per gate,
  `--window start`, 1.0 s, −23 dBFS RMS, 10 ms fades, 44.1 kHz PCM-24,
  ≤8/12 plus per-instrument demo acceptability, max three rounds, base seed
  20261105 per gate); result records under `listening/G-00Xx/round-00N/`;
  responses `iterate` and `proceed-with-rescope` added alongside the
  existing `proceed-with-changes` (DD-only, DR-10 preserved; algorithm
  changes take the normal plan/test amendment path, never undocumented DD
  edits). Vendored canonical pair tools from qualitycoding/skills @
  7915c7b7e0cecbee5116e72a4cf5699383df5983: scripts/make_blind_pairs.py
  sha256 3c4f75854e2a692d3a77460d470e289be405c2166bbc30abbd4eeb053d6824c7;
  scripts/score_blind.py sha256
  f2d9ea5c76a731fd3dd553d698a9f1a92b393d272f6ea898e6a9e5cbde49defa.
  Repository remains at S-008 awaiting-G-003a; original G-003a evidence
  retained; G-003a round-001 blocked on missing redistribution-compatible
  references (`listening/G-003a/round-001/result.json`).


## Addendum v3.9 decisions (2026-11-02)

- **D-900** — Planning-only amendment. Product scope, public interfaces,
  expected test behaviour, performance targets and human gates do not change,
  except the mandatory split G-003 lesson/knowledge store semantics.
- **D-901** — Source-branch drift: the planning source branch tip `86d2418509f5`
  is the rollout phase's `plan: add protocol v3.9 addendum` commit, a direct
  child of the audited source commit `35cc365580a7`. The implementation
  branch therefore descends from `86d2418509f5`, which itself descends from the
  audited commit; no newer planning was overwritten or rebased away.
- **D-902** — No platform expansion: no new OS/architecture/runtime support is
  claimed; CI coverage is recorded as plan-level jobs/waivers only.
- **D-903** — No release, deployment or package publication is authorised or
  planned by this amendment.
- **D-904** — Ambiguities resolved from existing plan artifacts and repository
  evidence only; defaults follow the addendum's no-added-platform / explicit
  waiver rule.
- **D-905** — Local build and test execution is not available in the ephemeral
  sandbox; the CI matrix jobs added to the plan are the authoritative execution
  venue (honest-verification substitution, see DEVIATIONS.md).
- **D-906** — Fresh-context independent review is unavailable in this
  environment; the cold read is recorded as a substitution with High risk
  (S-ADD-090), not claimed as an independent pass.
- **D-980** — Mutation testing design: see `reviews/MUTATION.md` (priced
  three-tier trigger strategy, one aggregator job, report-based score gate).

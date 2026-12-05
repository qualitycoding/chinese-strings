# Deviations

| Date | Step | What | Why |
|---|---|---|---|
| 2026-10-03 | S-005 | `DispersionFilter` uses second-order allpass sections (two sections for `numSections = 4`, coefficients reported as lattice reflection coefficients, all |k| < 1) instead of N identical first-order sections. | Spike on the planned design: 4 first-order sections leave ~9.8 cents error on yehu partial 5 (frozen T-021 requires ≤ 3 cents); first-order chains up to N=16 still miss (3.6 cents); 2 second-order sections fitted by least squares reach 0.26 cents. Reversible, DSP-internal, no test or interface change. |
| 2026-10-03 | S-005 | Private members/ctor/dtor of the classes in `core/include/cs/Dsp.h` replaced by pimpl state. | Implementation detail; no public signature changed (D-020). |
| 2026-10-03 | S-005 | Pluck excitation = comb-filtered impulse pair injected into the loop (no spring-finger junction constant k). | Open-loop input injection keeps the loop passive by construction; the spring junction adds nothing testable. |
| 2026-10-03 | S-006 | KBM mapping fields are range-checked before the library builds the tuning (`core/src/Tuning.cpp`). | T-100 fuzzing found signed-integer overflow inside tuning-library (KBM key index → scale rotation count). Regression input kept in `tests/fuzz/regressions/`; rerun of T-100: 2,768,345 runs / 301 s, clean. |
| 2026-10-03 | S-007 | Plucked voice adds a direct pick-attack transient (0.35 × low-passed excitation) to the loop output. | T-039 (sample-accurate onset within 64 samples) cannot be met by loop output alone for low strings (first bridge arrival is one period later). DD value. |
| 2026-10-03 | S-007 | `designsFor` caches per-note string designs per (instrument, fs) behind a mutex. | Keeps `setInstrument` / `EngineHost::requestInstrument` cheap (T-031 builds ~190 engines, T-044 requests 200 instruments). Control-thread only. |
| 2026-10-03 | S-008 | Bow velocity = (0.04 + 0.20·BowSpeed)·(0.4 + 0.6·velocity) m/s and force = (Z·v/β_eff)·(0.15 + 1.35·BowPressure) N, instead of 0.05 + 0.45·BowSpeed m/s and 0.05 + 1.95·BowPressure N. | The first bowed voice (force ∝ Z·v/β with a larger span) gave erratic pitch (±10–180 cents). String impedance differs 4.5× across the eight instruments, so one absolute force cannot sit in the Schelleng window for all. The plan's literal formulas were NOT run through the pitch sweep; for the erhu default they give 2.0× the scaled reference, mine 0.8×. Allowed by the plan's On-failure line for S-008 (DR-10: adjust bow force DD values before touching algorithms). |
| 2026-10-03 | S-008 | `BowJunction` derivation corrected: load line uses F/(2Z); sticking returns 1 − 2⁻³⁰ (ρ̂ → 1), slipping ρ̂ = (a − v)/a. Comment in `Dsp.h` updated (no signature change). | The earlier form (ρ̂ ≤ ½) used the wrong impedance and could not sustain a Helmholtz motion. T-013 (ρ̂ ∈ [0,1), grows with force) passes unchanged. Plan item C-062's wording should be read this way. |
| 2026-10-03 | S-008 | Per-note closed-loop calibration of the bowed loop (lock factor from the mean stretched-partial ratio, then trimmed by simulating the real voice at pressure 0.5 and validating at 0.25 and 0.8); loss split between nut and bridge segments in proportion to length; bridge-segment length Db nudged ±3 samples (up to ±5 more, then dispersion-free) where a note will not lock. `core/src/Designs.cpp`. | A bowed stiff string locks to about the mean of its stretched partials, not to the loop's phase-delay fundamental; without this T-031 failed. Cost ≈ 2 s per bowed instrument per sample rate on first use (cached); T-043/T-044 now ≈ 45 s each. 18 of 254 notes remain outside ±3 cents (see `renders/G-003a/report.md`). To revisit in S-015 (DR-03). |
| 2026-10-03 | S-008 | Bowed techniques (pizzicato, harmonic, tremolo, glissando) and the "noise suppressor" (S-008 actions 1–2) not implemented in S-008; to be done in S-009 with T-035..T-040. | Their tests and the keyswitch routing are S-009 deliverables; G-003a evidence (open strings, scale, legato, vibrato) does not need them. |
| 2026-10-03 | S-008 | Yehu/banhu radiation: normalised by mean power over [lowest note, 6 kHz], 60 % wet / 40 % dry body signal, level trim 0.8 (DD). Legato note change: 25 ms output duck. Bowed voice output level 0.6 (DD). | The measured yehu response spans ≈ 47 dB; a peak-based normalisation left ordinary notes ≈ 35 dB down and a mean-power one clipped (+3.9 dBFS). The duck hides a click when a legato change moves to another string design. Values are DD and can be changed at G-003a. |
| 2026-10-03 | S-008 | Added `CS_BUILD_TOOLS` CMake option (default ON), `tools/pitch_sweep/` (not in the plan's output list) and changed `.gitignore` to `renders/**/*.wav`. G-003a WAVs are published on branch `evidence/G-003a`, not on `impl/v0`. | The 32 WAVs are 86 MB; keeping them out of the implementation history. `pitch_sweep` makes the per-note pitch table in the report reproducible. |
| 2026-12-05 | S-008 (G-003a iterate) | Bowed voice gains an output-side expressive layer: band-limited bow noise (4 kHz, 0.15 × bow speed) and a slow random walk of output level (±8 %, ~0.12 s steps, 0.15 s smoothing). `Voice::setExpressive(bool)` added (internal); `calibrateBowed` switches it off. Per-note xorshift seed, deterministic, no allocation. | G-003a response `iterate`: all bowed instruments heard as too clean, too static and off in tone colour. Noise and drift were first put in the bow loop and then on the output with calibration still enabled; both moved open-string pitch (2–36 cents) and failed frozen T-031. Cause: the closed-loop calibration in Designs.cpp measures pitch from the real voice, so the added layer corrupted the lock-factor trim. Not an estimator problem: the frozen estimator and a harmonic-median estimator agreed. With the layer off during calibration all 42 non-fuzz tests pass and open-string error is unchanged (worst 0.64 cents). No frozen test changed. Added level is −23 to −31 dB re signal across the eight instruments; depths are DD, unverified by ear. Tone colour not addressed. |

## v3.9 addendum amendment (2026-11-02, branch `impl-v39-addendum-20261102`)

**Repository:** `qualitycoding/chinese-strings` — 2026-11-02.

1. **Source-tip drift (D-901).** Planning source branch tip `86d2418509f55342cde2839bc3f3cfacbf7a1a12` is the
   rollout phase's addendum publication commit, direct child of audited
   `35cc365580a77c6e27797bc278c8eeee6e0d58e6`. Implementation branch descends from the tip; nothing newer was
   overwritten.
2. **Git transport unavailable (D-905).** `github.com:443` git transport is
   blocked from this sandbox; all clone-equivalent reads used `codeload` and all
   commits/pushes used the authenticated GitHub Git database API. Remote SHAs
   were verified after every push via the refs API. The addendum's
   push-and-verify cadence was preserved in substance.
3. **No local build/test/mutation execution (D-905).** Estimates in
   `reviews/MUTATION.md` and the CI matrix are marked as estimates pending the
   first CI run; no unrun check is reported as passed.
4. **No fresh-context reviewer (D-906).** Cold read and adversarial review
   recorded as same-author substitutions with High risk, per S-ADD-090.
5. **Learning-store push deferred.** G-003 destinations requested; pushes
   await sign-off (do-not-push until then).

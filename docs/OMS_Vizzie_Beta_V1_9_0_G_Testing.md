# OMS Vizzie app [Beta V1.9.0] Testing

**Run date:** 2026-12-12  
**Current Unix Epoch:** 1797068209  
**Filename:** OMS_Vizzie_Beta_V1_9_0_G_Testing.md

---

## About This Document

How Vizzie is tested as of V1.9.0: checks run on each build, the audio calibration tests, the surfaces and sizes checked, what a browser test cannot reach, and what the product owner checks. It records the current practice; a component test suite like Mezcla's is not built yet.

---

## Table of Contents

**1. Testing Overview**  
**2. Test Layers**  
**3. Components and Test Order**  
**4. Test Content**  
**5. Build Checks**  
**6. Audio Calibration Tests**  
**7. Surfaces and Sizes**  
**8. What a Browser Test Cannot Reach**  
**9. Pass Criteria**  
**10. User Acceptance Testing**  
**11. What Is Not Built Yet**  
**12. Current Results**

---

## 1. Testing Overview

Every Vizzie build is checked in a browser by Claude before the product owner sees it, then by the product owner on the live site and his devices.

**Specs**
- **Who:** Claude writes and runs the checks (SDLC 7.1); the product owner runs acceptance testing (SDLC 7.2).
- **When:** each iteration build checks its own change and what sits next to it. A release has no extra sweep beyond the last build's checks.
- **Where:** headless Chromium (Playwright) in Claude's workspace, the build loaded as a file or served under the site's host name.
- **Record:** each build's notes end with what was checked and the result, and "Nothing else changed". The PM's BLOG history carries the result and the product owner's verification.

---

## 2. Test Layers

Each layer catches a different kind of fault.

| Layer | What it runs | Catches | Can't catch |
|---|---|---|---|
| Build checks | the build in headless Chromium, by script | layout, sizes, behaviour, page errors | real GPU, real touch, sound |
| Audio calibration | the build's real Web Audio and worklet, headless | drift, phase, load thumps, KEY LOCK fidelity, CPU | how it sounds |
| Live site | the build served as vizzie.onemanshyo.com | the website case: Pocket Rave, Yodega, Beam Me Up content | a real phone |
| UAT | the product owner on the Mac, iPad and iPhone | sound, feel, look, touch, workflow | nothing by design, but it is by hand |

---

## 3. Components and Test Order

Checks follow the app's structure from the Cortex out (C 2 to 10), so a change is checked where it lives and where it touches.

**Specs**
- **Cortex first:** a change to the clock, the audio engine, KEY LOCK or Music Understanding runs the audio calibration tests (6).
- **Deck controls:** one code for every deck (C 4), so a control change is checked on PLAY and on both PERFORM decks.
- **Surfaces:** a PLAY change is checked on standard PLAY and on Pocket Rave (7); PERFORM is checked only when the change reaches it.
- **Authoring:** a template or shader-build change is checked by building shaders in CREATE (software WebGPU) and reading the console for GPU errors.
- **Untouched parts** are not rechecked.

---

## 4. Test Content

Checks use the product owner's own content and Chippy; no other artist's music.

**Specs**
- **Chippy:** with nothing loaded the deck plays Chippy's tune with its own lanes (C 7.12), so most checks need no file.
- **Songs:** Ain't No Trick and copies made from it, with their AMUs; LIBRARY checks use a few songs, shaders and a set of pairs (for example 3 songs, 4 shaders, a set of 2 songs paired with 2 shaders, V1.8.15g).
- **Shaders:** the default scene, the templates' defaults (Default Cube, Default Stage) and test shaders.
- **Audio calibration:** synthetic signals made by the test (a click track, a test mix), not songs (6).
- **Never:** other artists' songs, AMUs or sets.

---

## 5. Build Checks

Each build is made by a script from the build before it and checked by a script that drives the page.

**Specs**
- **Build:** every replacement must match exactly or the script fails; the script block is syntax-checked before testing.
- **Drive:** Playwright opens the build, sets the window size or a touch phone profile, clicks, taps, types and drags as a person would, and reads element sizes, positions, states and messages from the page.
- **Measure, don't eyeball:** checks state numbers (widths, heights, row counts, lit buttons, percentages) and compare them to the change's spec; a regression measures the old build the same way.
- **Page errors:** every check listens for page errors and console errors; any one fails the build.
- **Notes:** the "Checked" section of the build notes lists each case and its result.

---

## 6. Audio Calibration Tests

The audio tests measure the clock and the audio engine against a known signal (C 3.6, BLOG0229).

**Specs**
- **Run on:** any build that touches deck audio, the clock or KEY LOCK; the five results go in its notes, in order and in these units.
- **1. Drift** (ms): a 200 s click track at ×1.06 and with tempo jumps; the last 10-second window within 5 ms of the first.
- **2. Two-deck phase** (beats): both decks, tempo jumps, the app hidden and shown; constant within 0.001 beat.
- **3. Load thump** (peak): a load at volume 0 in six cases, KEY LOCK on and off; below 0.0001.
- **4. KEY LOCK kick fidelity:** a 30 s test mix stretched at seven ratios, each kick correlated with the source.
- **5. CPU** (ms/s): the stretcher's render time per second of audio.

---

## 7. Surfaces and Sizes

A PLAY change is checked on every surface it can appear on.

**Specs**
- **Standard:** desktop windows, including the narrowest that keeps the full app, and a short, wide window (compact is by width only, V1.8.15e).
- **Pocket Rave:** a touch phone profile at 320, 375, 390, 393 and 430 px wide, portrait; the Canvas view and the Controls view; taps, double taps, pinches and holds.
- **Website case:** the build served under vizzie.onemanshyo.com (a mapped host), so the site-only behaviour runs (PLAY opens, Pocket Rave, Yodega).
- **Off-site:** CREATE and compact authoring.
- **Sizes stated:** each check names the sizes it ran at.

---

## 8. What a Browser Test Cannot Reach

Some things only the product owner can check, and each build's notes say which.

**Specs**
- **WebGPU on a real GPU:** headless Chromium uses software WebGPU; it shows that shaders build and run without errors, not how they look or how fast they draw.
- **Real touch:** synthetic touches stand in for fingers; the feel of a glide, a hold or a pinch on an iPhone or iPad is checked by hand.
- **Sound:** the tests measure the audio; nobody listens in a test.
- **Real songs and sets:** the product owner's library at full size.
- **Hardware:** the Midi Fighter Twisters are checked with a test shaped like the device's messages, then by hand.

---

## 9. Pass Criteria

A build passes when every check its notes list passes with no page errors.

**Specs**
- **Iteration:** the change's own checks, its neighbours on every surface it reaches (7), and, if it touches audio, the five calibration results (6).
- **Regression:** a behaviour a check found broken is measured on the build before as well, so the notes show the change fixed it.
- **No assumed passes:** a check that could not run is listed under what could not be tested, never as passed.
- **Release:** the last iteration's checks have passed and the product owner has verified it on the live site.

---

## 10. User Acceptance Testing

UAT is the product owner checking a build on the live site and his devices.

**Specs**
- **Where:** the published site (the build pushed from the Pub), on the Mac in Chrome and on the iPad and iPhone.
- **What:** each BLOG in Review carries a next action saying what to do and what he should see.
- **Done:** only the product owner moves a BLOG from Review to Done; a failed check sends it back to Doing with his finding in the history.
- **Parity:** a change that Mezcla also carries is verified in Vizzie first, then carried to Mezcla macOS and iPadOS.
- **Release gate:** one review of the deliverables before the commit and push.

---

## 11. What Is Not Built Yet

Vizzie's checks are per build; there is no standing suite that reruns them all.

**Specs**
- **No regression suite:** each build's check script tests its own change; earlier checks are not rerun, so a later change can break an earlier fix unseen until UAT.
- **Next:** a component suite like Mezcla's (G, Mezcla V1.9.0): one file per component in the Cortex order, rerun by component and in full before a release, one song only.
- **No runner:** checks run in Claude's workspace, not on the product owner's Mac; audio calibration needs Chromium's Web Audio, which the workspace has.

---

## 12. Current Results

V1.9.0 is V1.8.16e with its version labels changed, and V1.8.16e's checks passed.

| Build | Checked | Result |
|---|---|---|
| V1.8.16e | three shader builds back to back (Stage, Cube, Stage), typed zoom (42 sets 42 %), page errors | passed; no GPU errors |
| V1.8.16b to 16d | CLEAR to the default shader; Default Cube and Default Stage built and switched | passed; published |
| V1.8.15g to 15m | LIBRARY filters, SETS toggle, selection keys, the row menu | passed; verified by the product owner on the live site |
| V1.9.0 | the label change only | the seven labels read V1.9.0 |

---

**END OF DOCUMENT**

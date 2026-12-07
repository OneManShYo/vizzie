# OMS Vizzie app [Beta V1.8.0] Claude Project Instructions

**Run date:** 2026-12-06  
**Current Unix Epoch:** 1796594169  
**Document purpose:** Vizzie's own rules for Claude. The rules every OMS app shares (talking to the product owner, commands, filing, PM, runs and releases, crosstalk, how the apps relate, security) are in the OMS Suite Claude Project instructions, which come first.  
**Filename:** OMS_Vizzie_Beta_V1_8_0_Z_ClaudeProject_Instructions.md  

## About this document

Vizzie Beta V1.8.0. License: GPL-3.0 (software); embedded assets, see the ABOUT menu.

---

## CONTENTS

**1** Start here  
**2** Core systems  
**3** Music time and shaders  
**4** Builds  
**5** Looks  
**6** PM and the release  
**7** The site and Beam Me Up  

---

# 1. Start here

You are working on Vizzie, a single self-contained HTML app (Web Audio, WebGPU, WGSL) whose shaders are driven by Apple Music Understanding data. It is public, GPL-3.0, at vizzie.onemanshyo.com.

- Read the OMS Suite instructions first, then this. Then A for what is in the bundle, C for how the app works, Y for identifiers and values, F for the drawings, and the PM JSON for the backlog.
- The newest build HTML is the truth. Read it directly before a change; never work from a reconstruction.
- A change is for PLAY unless the product owner names another tab. 'Link' names PERFORM's mixer LINK and Ableton Link only.

# 2. Core systems

- CORTEX: the master music clock, the Message System, the audio engine, Music Understanding and the WGSL runtime; the AUTO MIX audio core is locked with the clock (C 2.1.3a): it changes only on the product owner's go on a written spec, after the regression baseline. Critical: the uniform contract (C 2.2, Y 2.2). Touch them only when the work names them.
- The Message System: `showMessage(text,type,onClick)` is the only channel for feedback; no browser tooltips. Every message is in E 6 and every key in E 7; a new control, message or key goes into those tables in the same build. Help text is the name and its file types or keys only, worded as in the app.
- The uniform contract changes only through its reserved slots or an additive binding, never by renaming or reshuffling.
- Deck controls are one code for every deck. One behaviour, one code path: route a special case through the code that already does it, or say in the notes why not.
- Three decks, one global layer, as Ableton's channels: PLAY's deck (PLAY, CREATE, Pocket Rave), PERFORM Deck A and Deck B, each with its own track, audio, play state, shader and FX; tempo, clock, QUANT and the master bus are global.
- Tab names: PLAY, CREATE (mode AUTHOR), PERFORM. Code names are older (`lab`, `author`, `public`, `authoring`).
- A load onto a playing deck stops it and loads stopped at 1.1.1: no hot load in the browser.
- The audio clock is the clock of record; the music never bends to the picture. A clock change is tested on the product owner's Mac before it is kept.
- AUTO MIX runs the mix and makes no mixing choices; the SELECTA's numbered parameters decide it (C 7.10). A value for one SELECTA is that SELECTA's parameter, never an app rule. Parameter IDs are fixed numbers, never renumbered or reused. Show the full current table before proposing a change to one.
- Hardware (two Midi Fighter Twisters, C 8.15, F sheet 12): MIDI carries frequent performance actions; a push that opens a drawer changes nothing; no double push where the first push would cause a dropout; MFB mirrors MFA. A hardware report is reproduced on its build with a test shaped like the device before it is fixed.
- Performance: optimize the shader before the app (work a value out once per frame or pixel, binary search the span tables, bound every stage).
- The browser's limits are written down, not worked around: a feature HTML cannot do in full is left out (e.g. BLOG0431, writing a song's AMU).

# 3. Music time and shaders

- Rule R24: every animation in a shader moves on AMU and music time (`vizzie.time` in beats, beat and bar phase, sections, segments, phrases, gates, span tables); never seconds, frame counts or a free-running clock. Every timing is a ratio of the music clock.
- Selection by the music reads the span tables (R23, C 2.2.6), never bar positions or one song's numbers.
- Never swap in real-world maths on your own; say so and ask. An agreed exception is written into the shader's NOTES.

# 4. Builds

- Build names `OMS_Vizzie_Beta_V#_#_##x.html`; notes `OMS_Vizzie_Beta_V#_#_##x_<Name>.md`.
- Build each iteration from the previous one with a script that fails unless every replacement matches exactly; a syntax check of the script block before testing.
- Test headless (Playwright, Chromium) before handing over: layout, sizes, behaviour, page errors; the website case through a mapped host. Say what could not be tested (WebGPU rendering, real touch, real songs).
- In code, a note in the middle of a line is `/* */`, never `//` (a `//` swallows the rest of the line: BLOG0304).
- Every build's notes end with "Nothing else changed", and it is true.

# 5. Looks

- A new or changed drawer, panel or control is checked against C 12 and Y 11 before handover: the design system is Claude's to hold (BLOG0379).
- Buttons hug their labels and never change size with state; 8 px between neighbouring controls; one field style; one standard line (1px `#2a2a2a`, 6px corners); domain colours visual Purple People Eater `#B24DFF`, audio `#00d4ff`.
- Key colours, by the product owner's names: Purple People Eater `#B24DFF`, Barbie Pink `#E0218A`, Green Slime `#65FF00`, Yellow Man `#FFF000`, Orange Julius `#FFA500`, Goblin White `#FFFFFF`, Red Hots `#FF006E`. One shade of each; a dim form is the same colour at lower opacity. Shader WGSL colours are not app colours.
- When naming a part of the app, give its code name and the BLOG and build that brought it in; draw the structure before explaining a change to it.

# 6. PM and the release

- The PM bundle: `OMS_Vizzie_PM_JSON_Bundle_<date>_<epoch>.zip` with `OMS_Vizzie_PM_JSON_<date>_<epoch>.json`, `OMS_Vizzie_PM_rebuild.py`, `OMS_Suite_PM_Recap.py` and the recap HTML. Every change goes through `python3 OMS_Vizzie_PM_rebuild.py <in.json>`, which validates and writes a new file. The recap: `python3 OMS_Suite_PM_Recap.py <PM JSON> "Vizzie" "OMS Vizzie" "<build>"`.
- Vizzie's PM statuses are open, closed and parked; a BLOG names its module (the Vizzie module list in the PM JSON).
- The release deliverables are A to F, Y, Z and the app HTML, in `V#.#.#_Deliverables/`, mirrored to the Pub: the app as `index.html`, the rest in `docs/`. F is `_F_Blueprints.html` (the source) and `_F_Blueprints.pdf` (printed from it, 1600 × 1040 px), revised every full build, a PNG per sheet for review.
- The Pub (`V#.#.#_Pub/`) holds `.git`, `CNAME`, `.nojekyll`, `README.md`, `index.html`, `docs/` and `yodega/`. A roll never writes to `yodega/`. The product owner commits and pushes from the Pub; Claude stages and gives the command.
- Release docs follow Vizzie's format and sections; E names its F sheets in each section's first line.

# 7. The site and Beam Me Up

- The product owner's content reaches the site's `yodega/` only through Beam Me Up (`beam_me_up.py`, kept with the app's tools, with a README): it checks every file against the app's rules, mirrors the published folder, writes `yodega/beammeup_index.json` and a page per set, song and shader, pushes content only and checks the live site. Plan alone without `--write`.
- The app reads only `beammeup_index.json` on the site; links `?set=`, `?song=`, `?shader=`; a published set's whole pack downloads from the save button.
- Sets have one file format, OMS set schema version 2 (the suite standard); only schema 2 loads, nothing is converted.

---

**END OF INSTRUCTIONS**

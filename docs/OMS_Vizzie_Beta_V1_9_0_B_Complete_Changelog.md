# OMS Vizzie app [Beta V1.9.0] Complete Changelog

**Run date:** 2026-12-12  
**Current Unix Epoch:** 1797067908  
**Document purpose:** The readable version of the PM backlog: the BLOGs each release packaged, grouped by release, newest first, with the builds that carried them.  
**Filename:** OMS_Vizzie_Beta_V1_9_0_B_Complete_Changelog.md  

## About this document

Vizzie Beta V1.9.0. License: GPL-3.0 (software); embedded assets, see the ABOUT menu.

Versions are major.minor.iteration; a full package rolls the minor, and the iteration line before it becomes that release's iterations. Letters are revisions of the same piece of work.

---

## V1.9.0

Packages the V1.8 iteration line (V1.8.01a to V1.8.16e). Baseline V1.8.16e. Pocket Rave becomes PLAY in modules at phone width, standard PLAY takes the same five-module system, every panel uses the knob modules, the LIBRARY's MUSIC and VISUALS become filters, and authoring starts from a parent template with two defaults.

- **Pocket Rave (phone width)**
  - **Module lines and header icons** (BLOG0474 · V1.8.01a to 01g, 06a, 06b, 07a to 07d, 08a, 08b): VISUAL, MUSIC, LIBRARY and MUSIC UNDERSTANDING each in a module line, section titles as icons, the LIBRARY's controls in its header, the MUSIC UNDERSTANDING chips as coloured bars, PLAY, CUE and LOOP as symbols, one tight spacing set; a tap on a header's pipe or icon hides or shows its module (MUSIC UNDERSTANDING expands up instead).
  - **Panels in the LIBRARY's place** (BLOG0475 · V1.8.02a, 02b, 03a, 04a, 05a): SELECTA, EQ, FX and settings open in the LIBRARY's place and width, as tall as their content; settings grow down over what is below when taller.
  - **A pinch is the header tap** (BLOG0477 · V1.8.09a, 09b): a pinch out opens the Canvas view under the ONEMANSHYO header, a pinch in goes back; nothing covers the header; the Canvas view is the same by either path.
  - **GLOBAL on top** (BLOG0485 · V1.8.12a): GLOBAL's row above VISUAL; the status line leaves the footer; instrument lanes at half height.
  - **HELP tab** (BLOG0486 · V1.8.12b): PLAY, HELP, ABOUT, LEARN; HELP's two columns stacked.
  - **Panels and MUSIC UNDERSTANDING** (BLOG0490 · V1.8.14b; BLOG0491 · V1.8.14c): expanding MUSIC UNDERSTANDING closes an open panel; its expand stays on the screen with MUSIC and the LIBRARY open.
  - **One glide** (BLOG0478 · V1.8.15d): every panel and collapse moves with MUSIC UNDERSTANDING's slide (height, 0.26 s).
  - **Compact by width only** (BLOG0781 · V1.8.15e): a short, wide window keeps the full app; only a portrait window switches to Pocket Rave.
- **Standard PLAY**
  - **Five modules** (BLOG0483 · V1.8.11a, 11b, 11d, 11e): GLOBAL, MUSIC, VISUALS, LIBRARY and MUSIC UNDERSTANDING in module lines; section titles as icons; panel headers carry a section label, not a button copy.
  - **Audio first** (BLOG0484 · V1.8.11c): AUDIO before VISUAL in EQ and settings; EQ and FX show an audio dot and a visual dot on their buttons.
  - **Knob modules** (BLOG0487 · V1.8.13a, 13c): SELECTA, EQ, FX and settings use one knob module (knob and value chip, one readout in the header), at most six a row, sized from the panel's width.
  - **Reset on touch** (BLOG0488 · V1.8.13b): press and hold EQ, FX, the gear or SELECTA for a Reset menu; SELECTA's button shows two dots when changed.
  - **VISUALS header** (BLOG0492 · V1.8.14d, 14e): SHOUT OUT and the banner are its first two buttons, on both surfaces; Code shows "</>", Pop Out its corner arrow.
  - **SHOUT OUT lines scroll together** (V1.8.16a): when either credit line is too wide, both scroll right to left together and pause off screen; no jerk at the loop.
- **LIBRARY**
  - **Touch drag** (BLOG0489 · V1.8.14a): a held row reorders and drops onto or into the QUEUE on touch; the drop line is straight.
  - **The list fills its module** (BLOG0782 · V1.8.15f): no gap under the list.
  - **MUSIC and VISUALS are filters** (BLOG0783 · V1.8.15g to 15j): ALL removed; MUSIC and VISUALS filter whatever list shows (the LIBRARY, a set, the QUEUE), nothing lit means everything; X clears everything; SETS is a toggle.
  - **Selection keys and remove only** (BLOG0784 · V1.8.15k to 15m): Shift+arrow extends the selection, Cmd-A selects every row; the row menu offers Remove music only and Remove music and paired visual (visuals likewise).
  - **CLEAR resets the shader** (BLOG0790 · V1.8.16b): CLEAR puts PLAY's shader back to the default with Chippy and the default art.
- **MUSIC UNDERSTANDING**
  - **Typed zoom** (BLOG0787 · V1.8.16e): double-click the piano roll's zoom field and type a %; Enter sets it, Escape keeps the zoom.
- **AUTHORING**
  - **Parent template, two defaults** (BLOG0785 · V1.8.16c, 16d): one parent template (harness, camera, grid, overlay) with DEFAULT STAGE (BoxBot Squint, back wall and floor, for scenes) and DEFAULT CUBE (an SDF cube in Blender's default greys, for assets), chosen in a TEMPLATE section.
  - **Shader build race** (BLOG0786 · V1.8.16e): when two shader builds overlap, the newest wins; found in the Lab.
- **Fixes**
  - **PLAY / PAUSE click** (BLOG0476 · V1.8.08c): a mouse click anywhere on the button plays or pauses (the word is written only when it changes).
- **Code**
  - **One design system** (BLOG0482 · V1.8.10a, 15a to 15c): tokens on :root for lines, corners, padding and gaps; one placer for moved parts in place of eight; retired Pocket Rave parts removed. No visible change.

---

## V1.8.0

Packages the V1.7 iteration line (V1.7.01a to V1.7.18g). Baseline V1.7.18g. The LIBRARY becomes a working surface: a QUEUE built by drag, add folder, drag to reorder in every view, multi-select, swipe to delete, a row menu and the same controls in every view; a save writes exactly what the LIBRARY shows, named by the set's name, date and epoch. AUTO MIX is on whenever the app opens; MIX PT counts back from the song's end by section, segment or phrase, and the mix zone is a tint on the waveform. No content in the code: Chippy is the demo, and everything else comes through Beam Me Up and links, with whole packs downloadable from the site. Pocket Rave is PLAY's own parts, the full app shows only where its page fits, and full screen fills the window by pinch.

- **LIBRARY**
  - **QUEUE** (BLOG0414 · V1.7.08a): after SETS, a temporary list built by dragging rows (or a press and hold on touch) from any view; it follows every list rule (play rule, REC, AUTO MIX, pairs, save).
  - **Add folder** (BLOG0435 · V1.7.11a): a folder picker beside add files; the folder and its subfolders go into the same intake as a dropped folder. Not on iPad or iPhone.
  - **Sets open cleanly** (BLOG0432 · V1.7.13a; BLOG0439 · V1.7.13c): a set zip on an empty deck opens the set first and loads its first song once; set files that share an id open the highest setVersion.
  - **Drag to reorder** (BLOG0441 · V1.7.13c; BLOG0453 · V1.7.15a): every view keeps a manual order from a drag, shown by a line where the row lands; a column click replaces it. A row lands only on a list place, the QUEUE or PLAY's music row; internal drags never show the drop zone.
  - **The save writes what the LIBRARY shows** (BLOG0440 · V1.7.13c; BLOG0454 · V1.7.15a): the rows on screen, in that order, with their pairs and automation; "Save OMS set: no songs in the list to save" when there are none.
  - **LIBRARY expand** (BLOG0451 · V1.7.15a): the list stays where it is and only its bottom edge moves down and back.
  - **Set file names** (BLOG0457 · V1.7.17a; BLOG0472, BLOG0422 · V1.7.18e): every save, re-save and SELECTA recording is `<SetName>_<YYYYMMDD>_<UnixEpoch>.omsset`, the id the same string; & becomes And, then only letters, digits, - and . stay; unnamed, the QUEUE or an unnamed recording: OMS_Vizzie_Set.
  - **Drops by kind** (BLOG0460, BLOG0461 · V1.7.17a): on PLAY a song lands on the music row and a shader on the stage; a QUEUE row dropped nowhere stays in the QUEUE.
  - **Sets and pairs into the QUEUE** (BLOG0458, BLOG0459 · V1.7.17b): a set onto the QUEUE brings its songs in order, each paired song's shader after it; SETS rows reorder by drag.
  - **Multi-select** (BLOG0462 · V1.7.17c): Shift-click a range, Cmd or Ctrl-click to add; a drag carries the selection in list order.
  - **Swipe to delete** (BLOG0464 · V1.7.17d): a swipe left on a row (touch or a two-finger trackpad swipe) shows Delete at its right end.
  - **The same controls in every view** (BLOG0465 · V1.7.17e): swipe Delete and the Delete key on every row (out of the QUEUE, out of SETS, else out of the LIBRARY); a row menu on right-click or a still press and hold (Load or Open, Add to QUEUE, Remove); SETS sorts by NAME or TRACKS; multi-select in every view; Delete in Red Hots.
  - **Re-saves keep everything** (BLOG0421, BLOG0423 · V1.7.18e): every pair the set came with stays, its shader loaded or not; a row with no BPM takes its song's.
- **AUTO MIX and SELECTA**
  - **AUTO MIX on at launch** (BLOG0433 · V1.7.12d), with its default settings; its button turns it off.
  - **FOLLOW with no pair** (BLOG0434 · V1.7.13a): a song with no pair takes the next shader from the list the music plays from (the QUEUE's shaders, else VISUALS; SHUFFLE one at random), mixed in by the Visual Mix.
  - **MIX PT** (BLOG0443, BLOG0445, BLOG0449 · V1.7.14a): the box picks the interval (SECT, SEG or PHR, a click steps it) and the knob counts 1 to 8 of it back from the song's end, where the mix starts; MIX DUR is the whole mix in bars from there (mix in, the bass swap, mix out), limited only by the song's end; the number sits beside each knob.
  - **Sets carry the knobs** (BLOG0444 · V1.7.14b; BLOG0452 · V1.7.15a; BLOG0455 · V1.7.16a): `pointUnit` in the set file (absent reads SECT); a set's automation.start sets the knobs (at load the first song's, while a song plays the next song's); every save writes automation.start on every song.
  - **The mix zone on the waveform** (BLOG0446, BLOG0447 · V1.7.14c): a tint behind the waveform, Orange Julius 50 % for the mix and Green Slime 40 % for the tempo glide, the crossfade lines Goblin White 80 %; over the zone the message bar shows the AUTO MIX message.
  - **SELECTA in the LIBRARY's frame** (BLOG0448 · V1.7.14d).
  - **SELECTA recording stops when PLAY is left** (BLOG0419 · V1.7.18e): leaving PLAY for PERFORM stops and saves it, as its button.
- **Music clock and tempo**
  - **QUANT on the screen** (BLOG0415 · V1.7.09a, 09b): while music plays, SHOUT OUT, Pop Out and its full screen land on the QUANT grid.
  - **A song's own BPM** (BLOG0427, BLOG0418 · V1.7.18e): a song loaded with nothing playing on its surface sets the TEMPO, on any deck; a stop keeps the BPM; PLAY again at a song's end starts it at its own BPM; a mix the song's end cuts short is whole bars.
- **No content in the code: Chippy** (BLOG0416 · V1.7.10a to 10c): with nothing loaded the deck holds Chippy's tune, its lanes made in code from a fixed seed; the examples loader, the example song and the embedded AMU are gone; content comes through Beam Me Up and links.
- **The missing-art cover** (BLOG0442 · V1.7.13b): the Yobot Squint from Wes's 2D SVG, black with Green Slime eyes and cups on Barbie Pink.
- **Piano roll** (BLOG0436 · V1.7.12a to 12d; BLOG0437 · V1.7.13a): a playhead button on PLAY's Music Understanding header (horizontal): on, the whole song across the roll at 100 % with the playhead travelling, the default; off, the playhead fixed in the middle. With the playhead on, a drag moves it 1:1 with the pointer.
- **GLOBAL and PLAY counters** (BLOG0408 · V1.7.02a; BLOG0412 · V1.7.06a): GLOBAL shows the session's position and time (counted while music plays; grey stopped, cyan playing, pink recording); the song's position and time sit after LOOP.
- **REC and playback**
  - **A picked chip clears** (BLOG0407 · V1.7.01a) on a track load, on Esc and on a second click.
  - **REC on long takes** (BLOG0411 · V1.7.03a): written to the browser's storage as it records, stopped cleanly before space runs out, saved to Downloads.
  - **REC records the mix** (BLOG0410 · V1.7.04a): the whole output after the safety limiter, so every song after AUTO MIX's handover is in the file.
  - **One play rule** (BLOG0409 · V1.7.05a): everything plays once and stops at its end; only LOOP repeats; when playback stops, REC stops and saves.
  - **REC file name** (BLOG0413 · V1.7.07a): `Vizzie_<build>_Shader_<w>x<h>_<Unix epoch>`.
- **Safety limiter: true peak** (BLOG0425 · V1.7.18e): the clip runs at 4x oversampling, so the output stays under 0 dBTP between samples.
- **Website packs** (BLOG0383 · V1.7.16a, 16b): on the website the save button downloads a published set's whole pack as one zip (songs, AMUs, covers, paired shaders), which drops back in as a set.
- **Surfaces**
  - **Rename and the banner button** (BLOG0470 · V1.7.18a): a double-click or a press and hold edits the artist name or the tagline; the red switch is decoration; the banner button (a biplane, right of the shaka on PLAY and PERFORM) turns the tagline on and off, and it scrolls left to right.
  - **Full screen by pinch** (BLOG0469 · V1.7.18b): full screen fills the window in any shape; a pinch out on the stage enters, a pinch in, a tap or Esc exits.
  - **Pocket Rave as PLAY** (BLOG0467, BLOG0468 · V1.7.18c): the controls view is PLAY's own parts in PLAY's order (PLAY tab, MUSIC header, transport row, LIBRARY with its expand, MUSIC UNDERSTANDING with all 12 lanes); MUSIC UNDERSTANDING's expand grows it up over the LIBRARY.
  - **The full app where it fits** (BLOG0466 · V1.7.18d; BLOG0428 · V1.7.18e; BLOG0473 · V1.7.18f): a landscape window shows the full app only where PLAY's or PERFORM's page fits it, measured from its rows; otherwise Pocket Rave. PERFORM's LIBRARY row wraps, so PERFORM fits down to about 1340 wide. A window too narrow at load shows the picture in Pocket Rave.
- **Beam Me Up v7.8** (BLOG0471 · V1.7.18a): the script and its README name no local folder.
- **QUEUE help** (BLOG0475 · V1.7.18g): the help line says swipe left or Delete removes a row and a row dragged out stays.
- **Documentation V1.8.0** (BLOG0474 · V1.8.0): the doc changes of this roll are listed in BLOG0474.

---

## V1.7.0

Packages the V1.6 iteration line (V1.6.01a to V1.6.10d). Baseline V1.6.10d. Sets become the way AUTO MIX plays: a set can be recorded from the SELECTA, carries each transition and the song's own changes, plays them back, and can carry the mixing data of a set made in Ableton (start bars, volume and low-band automation). The set file has one format, OMS set schema version 2. A safety limiter holds the output under -1 dB on every screen. User content reaches the website only through Beam Me Up, which checks every file against the app's rules, keeps the site equal to what is published and gives back a link for every set, song and shader. CREATE gains CHIPPY, a chiptune made from the loaded AMU.

- **LIBRARY and sets** (BLOG0385, Punchlist V1.6.01)
  - **A set row shows its tracks** (P1 · V1.6.01a): a double-click on a set shows its tracks and loads nothing; play carries on. The next song comes from the list that holds the playing song, else the list it was loaded from (`LIB.playRows`).
  - **An import opens its set** (P2 · V1.6.02a, 02b): a drop or add files that adds a set opens it (the first alphabetically when several); a zipped pack opens its set too.
  - **The example song streams** (P3 · V1.6.03a, 03b): Ain't No Trick streams from the website's address wherever the page runs, else from jsDelivr; the message bar says which. 03a was issued as V1.6.02c and not used.
- **CREATE: CHIPPY** (BLOG0385 P3 · V1.6.03c to 03g): Chippy V1.16.0's composition core and chip voices as a component, driven by the loaded AMU (seed, key, beat grid, per-bar map of drum, bass, vocal and other activity and pace). A smiley in CREATE's controls row, on by default (03d); a dice rolls a new seed over the same AMU, landing on the next bar (03f); it mutes while the audio is taken and picks up where the deck is (03g).
- **AUTO MIX and SELECTA**
  - **SELECTA knobs relabelled and re-ranged** (BLOG0385 P4 · V1.6.04a, 04b): MIX PT (segment lines before the last full section, last section to 10 segments earlier), MIX DUR (instant, 1, 2, 4, 8, 16, 32 bars), TEMPO DUR (instant, 1, 2, 4, 8, 16 bars), VIS MODE.
  - **SELECTA Automation Recording** (BLOG0387 · V1.6.05a to 05d): one SELECTA panel (header with record, the knobs, the tracker); record logs each mix with its knobs, each knob change and each tempo set; VIS FREQ (match, song/2, song/4, song/8, chaos) and VIS DUR (match, instant, 1 beat, 1 bar, 4 bars, 8 bars) join the knobs (05d); the panel opens only with AUTO MIX on (05c).
  - **A set carries its mixing style** (BLOG0376 · V1.6.05b, 07b): a recorded set plays back each transition (MIX PT, MIX DUR, TEMPO DUR, VIS MODE, VIS FREQ, VIS DUR, tempo) and each song's recorded changes; the knobs keep their own values. A recorded transition applies only when the song before it in the set is the one playing (07b); a drop that opens a set on an idle deck loads the set's first song (07b).
  - **Bar-pinned transitions and set mixing data** (BLOG0378 · V1.6.05c, 05d, 07a, 07b): a transition with no MIX PT is pinned to a bar of the outgoing song, up to 64 bars; a set can carry a start bar per song and volume and low-band automation, with a 24 or 48 dB/oct band split, followed in place of the SELECTA curve with AUTO MIX on.
  - **SELECTA recording works like REC** (BLOG0397 · V1.6.07c, 07d): one button starts and stops; stop writes the set at once and adds it to SETS; AUTO MIX off while recording writes it too.
  - **Fixes from the Mezcla runs** (BLOG0393 · V1.6.07c): AUTO MIX's incoming deck starts as playing (a `//` comment had hidden it); a set song's recorded changes replay when it loads again or jumps back.
  - **Recorded sets log both tempos** (BLOG0398 · V1.6.07d): the playing tempo and the song's native BPM.
- **OMS set schema version 2** (BLOG0401 · V1.6.08a; BLOG0399 closed into it): the one set file format for every OMS tool: `type`, `schemaVersion` 2, `id`, `name`, `setVersion`, `changelog`, `author`, `authorVersion`, `saved`, `tracks` (file, label, duration, bpm, startBar, automation: start, events, envelopes), `pairs`, `pack`. Only schema 2 loads; nothing is converted. A re-save raises `setVersion`, adds a changelog entry and keeps `pack`, automation and unknown fields.
- **Master Output: a safety limiter** (BLOG0402 · V1.6.09a): the last stage before the speakers, always on, on every screen: a compressor at -2 dB, ratio 20, its makeup gain taken back off, then a hard clip at -1 dB.
- **Beam Me Up** (BLOG0403 · V1.6.10a to 10d): the app reads the user's content folder (`BEAM_ME_UP`, `yodega/beammeup_index.json`) through the one intake (`intakeKind`); links open a song (`?song=`) or a shader (`?shader=`) beside a set (`?set=`); one AMU pairing rule everywhere (`amuKeys`: its own name or its `file` field). The Beam Me Up script (v7.6) checks every file against the app's rules, makes the site's folder equal to the published folder, writes the index and a page per set, song and shader, pushes and checks the live site. 10b was handed over and replaced by 10c before use.
- **Nomenclature: code names follow the screen** (BLOG0391 · V1.6.06a): comments use PLAY and CREATE; `PLAY_BTNS`, `PLAY_LANES`, `PLAY_STRIP`, `DECK_DEFAULT_WGSL`; a naming key at the start of the code.
- **Pocket Rave's two views named** (BLOG0394 · V1.6.07c): Canvas view and Controls view.
- **Documentation V1.7.0** (BLOG0405 · V1.7.0): the doc changes of this roll are listed in BLOG0405.


---

## V1.6.0

Packages the V1.5 iteration line (V1.5.01a to V1.5.20a). Baseline V1.5.20a. AUTO MIX and SELECTA V2: AUTO MIX runs the mix and makes no mixing choices of its own; each SELECTA is a set of numbered parameters (1 Zone, 2 Music Mix, 3 Visual Mix, 4 Tempo), keyed by numeric ID, with SELECTA ID 1 always present and supplying any parameter another SELECTA leaves out. The visuals mix with the music, by the SELECTA's Visual Mix. The SELECTA drawer becomes a knob panel (POINT · LENGTH · TEMPO · MODE). PLAY's headers are rearranged: what plays next sits on the MUSIC header, the VISUALS header gets FOLLOW and the visual list controls, the LIBRARY gets expand and add files. The four PLAY drawers follow the knob module; the PLAY row fits the stage in every window shape; knobs turn under a finger on touch. The AUTO MIX audio core is locked as Cortex.

- **AUTO MIX and SELECTA**
  - **SELECTA 1's tempo setting is not an app rule** (BLOG0365 · V1.5.01a, 01b): The V1.5.0 statement 'no beat mix past 5 %' was one setting of one SELECTA, built as a refusal for every mix. The refusal is removed; every transition mixes; the setting became SELECTA ID 1's tempo parameters (below).
  - **AUTOMIX & Selecta V2** (BLOG0366 · V1.5.01b, 01c, 01e): AUTO MIX makes no mixing choices: it runs the mix (button, preload, AUTO MIX Lock, handover, what ends a mix, waveform shading) and applies the selected SELECTA's parameters. SELECTAs keyed by numeric ID; name and style are labels. Parameter groups: 1 Zone (1.1 last full section minimum bars, 1.2 sections in the mix, 1.3 bars per section max, 1.4 mix point), 2 Music Mix (2.1 volume, 2.2 EQ low, 2.3 EQ mid, 2.4 EQ high, 2.5 isolator, 2.6 filter, 2.7 AFX, 2.8 TRIM), 3 Visual Mix (3.1 mode, 3.2 strength, 3.3 VFX, 3.4 RGB, 3.5 visual TRIM, 3.6 shader settings), 4 Tempo (4.1 in-mix tempo change, 4.2 post-mix adjustment duration, 4.3 post-mix maximum change, 4.4 post-mix tempo target). Built: 1.1 to 1.4, 2.1, 2.2, 2.5, 3.1, 3.2, 4.1 to 4.4. Visual Mix (01c): the incoming song's paired shader runs on AUTO MIX's hidden deck and mixes with the playing one through PERFORM's mix shader; the deck takes it at the handover. Tempo (01e): SELECTA ID 1 = 4.1 0 %, 4.2 16 bars, 4.3 not set, 4.4 the playing track's BPM; a 4.3 cap no longer freezes later mixes (TEMPO held as 'selecta', not as by hand).
  - **The AUTO MIX audio core is Cortex** (BLOG0368 · V1.5.01d): the AMU grid, Steering in normal play, the AUTO MIX Lock, no AMU Nudge, the hidden deck, preload and the no-gap handover are locked; a change needs the product owner's go on a written spec and passes the regression baseline (handover, sync, tempo, load errors).
  - **SELECTA knobs** (BLOG0369 · V1.5.17a, 18a, 19a): the SELECTA drawer is a knob panel: POINT (1.4: last · 2nd to last · 3rd to last), LENGTH (1.3: 4 · 8 · 16 · 32 bars), TEMPO (4.2: 1 · 4 · 16 bars), MODE (3.1: PERFORM's modes). Each knob sets the selected SELECTA's parameter for the session, from the next mix; the zone redraws at once. TEMPO IN MIX (4.1) shown inactive in 17a, removed from the panel in 19a (not built; held at 0). Full names in the message bar.
- **PLAY**
  - **VISUALS header: FOLLOW and the visual list controls** (BLOG0367 · V1.5.01d, 07a): FOLLOW · visual PLAY NEXT · visual CONTINUOUS · visual SHUFFLE, left of Code. FOLLOW on = the visuals follow the song pairs; a visual button turns it off and the visuals use their own list; FOLLOW again follows from the next song. The piano roll orientation moves to the Music Understanding header.
  - **Music Visual Pair in the LIBRARY filter row** (BLOG0370 · V1.5.01f, 10a): beside save, right of the filters.
  - **MUSIC header** (BLOG0371 · V1.5.08a): PLAY NEXT · CONTINUOUS · SHUFFLE · AUTO MIX · SELECTA on the MUSIC header, mirroring VISUALS; under the waveform PLAY · CUE · LOOP ........ EQ · FX · gear.
  - **Settings 8 across** (BLOG0372 · V1.5.09a, 11a): PLAY's Settings at the drawer's full width, 8 across; the shader's own settings follow with no empty slots; no scrollbar in PLAY's drawer.
  - **LIBRARY expand** (BLOG0373 · V1.5.12a, 13a, 15a): a bulleted-list button right of SETS slides the list down over Music Understanding's left half; Esc, the button or a drawer brings it back. The roll orientation icon becomes a cascade of 1, 2 and 4 bars (13a, 15a).
  - **LIBRARY add files** (BLOG0374 · V1.5.14a, 16a): a folder-plus button beside expand opens the system file picker into the same intake as a drop (iPad and touch).
  - **Drawers to the knob module** (BLOG0379 · V1.5.19a): EQ, FX, Settings and SELECTA each one outlined knob module per column, 6 px apart.
  - **Row fits the stage** (BLOG0380 · V1.5.20a): the MUSIC | VISUALS row is the stage's 16:9 height in every window shape; Music Understanding takes the rest (no maximum, at least 160 px); the LIBRARY list ends on a whole row.
- **Touch: a finger turns a knob** (BLOG0375 · V1.5.18a): a drag that starts on any knob turns it and never scrolls the page (iPad); SELECTA knobs drag, tap = next, double-tap = default.
- **Documentation V1.6.0** (BLOG0381 · V1.6.0): The doc changes of this roll are listed in BLOG0381.


---

## V1.5.0

Packages the V1.4 iteration line (V1.4.01a to V1.4.28b). Baseline V1.4.28b. The tabs are renamed PLAY · CREATE · PERFORM. PLAY gains AUTO MIX: each song mixes into the next at its last full section, by a SELECTA profile (SELECTA 1, house club), shaded on the waveform, with the tempo held through the mix and both decks locked to the audio clock. PLAY also gets EQ and Settings beside FX, sets that play from a double-click, and set links; Pocket Rave carries PLAY's list controls and plays its EQ and FX. Drops take zip files; PERFORM's strip becomes ISO · EQ · FX · MODE · gear, with the decks' Settings docked there; DECK LOCK decides whether a playing deck takes a song.

- **PLAY**
  - **Sets play from a double-click** (BLOG0333 · V1.4.01a): A set row's double-click, double tap or Enter applies the set, loads its first song with its pair and plays it, CONTINUOUS PLAY on; PERFORM unchanged.
  - **Cover placeholder** (BLOG0335 · V1.4.03a): Every load sets the cover from that song (a dropped cover, the MP3's art, else the Yobot Squint placeholder), as PERFORM's decks do.
  - **EQ · FX · Settings drawers** (BLOG0349 · V1.4.17a; open): EQ and a gear join FX at the controls row's right end, one drawer window; the EQ plays and the RGB colours the picture on PLAY; Settings leaves the VISUALS header.
  - **AUTO MIX** (BLOG0354 · V1.4.20a, 21a): A blender button after SHUFFLE: each song mixes into the next at its last full section on AUTO MIX's own hidden deck and mix strips; PLAY's deck takes the next song over at the end with no gap. SELECTA profiles (code); SELECTA 1, house club: two sections, the incoming song up with its bass out, the bass swapped on the EQ, the outgoing song out in the last bar.
  - **Mix zone on the waveform** (BLOG0356 · V1.4.23a, 23b; open): An Orange Julius zone and section lines, and the SELECTA's envelopes (incoming Green Slime, outgoing Goblin White; solid volume, dashed bass), on PLAY's and Pocket Rave's waveform.
  - **Tempo held during the mix** (BLOG0360 · V1.4.23c; open): The playing tempo holds through the mix; after it, a 16-bar glide to the new song's tempo; no beat mix when the incoming song would play more than 5 % off its own tempo.
  - **SELECTA button and picker** (BLOG0362 · V1.4.25a, 25b, 28a, 28b; open): A record button, leading the row's right group, opens the SELECTA picker in the drawer window. The AMU Nudge's sneaker button, added beside it, went with the AMU Nudge (28a, 28b).
  - **AUTO MIX Lock; AMU Nudge removed** (BLOG0357 · V1.4.24a, 26a, 26b, 27a, 28a, 28b; open): 24a measured each pair's kick offset and shifted the incoming song (the AMU Nudge); by ear it did more harm than good, and it was removed in 28a / 28b. 26a starts both decks on one audio-clock instant at fixed AMU speeds, with Steering off for them during the mix; 26b pulls the visuals smoothly to the audio during it. 27a (a clock change, below) was pulled. 28b = 26b without the AMU Nudge.
  - **Set name shown** (BLOG0358; open): Where to show the playing set's name is still to be decided.
- **Tabs renamed** (BLOG0355 · V1.4.22a; open): PLAY (was CREATE) · CREATE (was AUTHORING, mode AUTHOR) · PERFORM; the app text naming them follows; code names unchanged.
- **Pocket Rave**
  - **MUSIC and VISUAL headers** (BLOG0351 · V1.4.19a; open): MUSIC carries PLAY NEXT · CONTINUOUS · SHUFFLE · EQ · FX · gear, VISUAL orientation and REC, each running PLAY's control; EQ and FX play on Pocket Rave.
- **Drops**
  - **Drag and drop while playing** (BLOG0336 · V1.4.04a to 07a): Something playing = the LIBRARY only, on every tab; nothing playing = PLAY loads, PERFORM the LIBRARY only. On PERFORM, DECK LOCK decides whether a playing deck takes a song from the LIBRARY, a Twister or its pickers; shaders load any time.
  - **Zip files** (BLOG0340 · V1.4.08a): A dropped zip is opened in the browser and its files go through the folder intake; one line of counts.
- **PERFORM**
  - **Settings drawer in the mixer strip** (BLOG0341 · V1.4.09a): The strip becomes ISO · EQ · FX · MODE · gear (ISO and the gear as icons); the decks' Settings open from the gear, Deck A | Deck B.
  - **VFX switch on QUANT** (BLOG0342 · V1.4.10a): Switching a visual effect keeps its amount and lands on the next QUANT step.
  - **ISO drawer** (BLOG0343 · V1.4.11a, 11b): Large LOW · MID · HIGH knobs with the band curves behind them and ISOLATOR over them.
  - **SHOUT OUT in OUT on and off** (BLOG0344 · V1.4.12a): A Shaka in the MIXER header turns the credits off OUT and its pop-out only.
  - **Twister ports** (BLOG0339 · V1.4.15a): Only ports named Twister bind; other MIDI ports are ignored.
  - **QUANT audit** (BLOG0346): A read-only audit of what waits for QUANT and what acts at once.
- **LIBRARY**
  - **Save to X spacing** (BLOG0332 · V1.4.13a): The save button and X are 8 px apart.
  - **Focus outline** (BLOG0337 · V1.4.14a): No cyan border or glow on the list when it takes the keyboard.
  - **Playlist order after a sort** (BLOG0338): the product owner decided the look; no change.
- **Pop-out in full screen** (BLOG0348 · V1.4.16a; open): A pop-out's own timer runs the clock and the drawing when the main window's timer stops.
- **Yodega**
  - **Set link** (BLOG0334 · V1.4.02a): `?set=Name` opens the website with that set applied; the drop script writes a forwarding page per pack.
  - **Set link title and description** (BLOG0350 · V1.4.18a; open): The app takes the pack page's title and description.
  - **YoPacks layout and drop script v4** (BLOG0347): The Yodega folder mirrors the site; every pack rebuilt each run.
  - **Big Wheel Energy set removed from the website** (BLOG0361; open): `examples/` holds ANT only.
- **A slow frame bends the music** (BLOG0324 · V1.4.27a; parked): 27a removed the 0.1 s step cap on the audio clock, read the clock smoothly and pulled the music only past 8 ms; headless it passed, on the product owner's Mac the visuals were worse; pulled the same day.
- **Documentation V1.5.0** (BLOG0363 · V1.5.0): The doc changes of this roll are listed in BLOG0363.


---

## V1.4.0

Packages the V1.3 iteration line (V1.3.01a to V1.3.38a). Baseline V1.3.38a. Music and visuals pair: a song brings its shader, sets save as OMS set files with their pairs, and a dropped folder becomes a set; the artist's own sets reach the site as Yodega. SHOUT OUT is on by default, scrolls on the mixer and in square and vertical pictures, adds the tagline line, reads over a soft scrim and is recorded with the picture. REC records at the export size and the pop-out renders sharp at any size. Shaders read the AMU span tables (binding 2), and every animation moves on the music (R24). KEY LOCK leaves the interface; the visual level is named VISUAL, never video.

- **Music Visual Pairing** (BLOG0294 · V1.3.05a, 06a): Songs paired with shaders, so a song brings its visual.
  - **Music Visual Pair** (BLOG0295 · V1.3.05a): A button in each deck's controls row pairs the deck's song with its shader; loading a paired song onto any deck loads its shader too; session only.
  - **OMS set** (BLOG0296 · V1.3.06a): An `.omsset` holds one set (name, tracks in order with their `#EXTINF`) and the pairs of its songs; saved from the LIBRARY header, dropped to bring the set and the pairs back.
- **Folder drop makes a set** (BLOG0299 · V1.3.10a): A dropped folder of tracks with no `.m3u8` becomes a set named after the folder, tracks A to Z by file name.
- **LIBRARY sets sort** (BLOG0223 · V1.3.13a): With a set applied, the sort header sorts its tracks; a cyan dot puts the playlist order back.
- **Yodega** (BLOG0326 · open): the product owner's sets of music and shaders on the site, published by push, no app build.
  - **Site reads `./yodega/`** (BLOG0327 · V1.3.38a): The website loader reads `./yodega/library.json` beside `./examples/`; paths may include the drop's subfolder.
  - **Drop script** (BLOG0328 · yodega_drop.py): Builds a drop's `.omsset` and the Yodega `library.json` from a drop folder; nothing copied or moved.
  - **Push flow** (BLOG0329): Written into the packaging workflow.
- **SHOUT OUT**
  - **On by default** (BLOG0285 · V1.3.01b): The Shaka opens on.
  - **Mixer OUT scrolls** (BLOG0286 · V1.3.01e to 01j): One strip at the bottom of OUT and its pop-out, right to left: Deck A and its two lines, then Deck B; a deck with both levels at 0 is left out.
  - **The tagline line** (BLOG0288 · V1.3.01c to 07a): The header's tagline scrolls right to left across the top of the CREATE stage, the mixer OUT and both pop-outs.
  - **Square and vertical** (BLOG0297 · V1.3.08a): On CREATE the labels stay fixed and a long line scrolls under them.
  - **Tagline on and off** (BLOG0302, 0305 · V1.3.14a, 17a): Double-click the header tagline to turn the line on or off; it starts off on every load (grey off, Orange Julius on).
  - **Readable over any picture** (BLOG0314 · V1.3.27a): Solid white text over a soft dark scrim, bottom with the credits and top with the tagline, fading with SHOUT OUT over one beat.
- **PERFORM**
  - **Pop Out for OUT** (BLOG0284 · V1.3.01c to 01j): A Pop Out button at the MIXER header's far right opens the mix in its own window, SHOUT OUT and the tagline included.
  - **ISOLATOR drawer** (BLOG0291 · V1.3.01g, 01k, 02a): The isolator moves out of the MIXER header into its own drawer, opened by ISOLATOR left of EQ.
  - **DECK LOCK** (BLOG0283): Closed by the product owner without a build; the lock is unchanged.
  - **Meter red** (BLOG0282 · V1.3.11a): 0 dB shows Red Hots `#FF006E`.
- **CREATE**
  - **Music Understanding keeps its size** (BLOG0289 · V1.3.01a): In a smaller window the lanes keep their full-screen height and the LIBRARY gets the rest.
  - **FX dot and reset** (BLOG0292 · V1.3.03a): One dot lit while an effect is off neutral; Shift+click resets every effect.
  - **CONTINUOUS PLAY on by default** (BLOG0298 · V1.3.09a).
- **KEY LOCK removed from the interface** (BLOG0293 · V1.3.04a): The button goes from CREATE, AUTHORING and the PERFORM decks; every deck plays with KEY LOCK off.
- **VISUAL, never video** (BLOG0301 · V1.3.12a): The visual level knob is VISUAL (was VID) and the music level MUSIC (was AUD), in the app, messages, help, the Twister map (Visual Gain) and the docs.
- **TEMPO follows the song** (BLOG0303 · V1.3.16a): On CREATE the TEMPO follows the song's own tempo, on PERFORM the MASTER deck's tempo changes in proportion, until set by hand; a tempo-change song starts at its main tempo.
- **Bug: LIBRARY load kept the previous AMU** (BLOG0304 · V1.3.15a): A `//` note hid the AMU read for LIBRARY loads from V1.2.30a; the deck now takes the track's grid, chips and BPM.
- **Default scenes**
  - **Yobot position** (BLOG0306 · V1.3.18a to 18d, 21a): In the CREATE default scene the centre of the Yobot's head circle sits at 0, −0.12.
  - **Yobot at 75 %** (BLOG0309 · V1.3.22a): The Yobot is blended back at 75 % as one layer, so the shader shows through it.
  - **AUTHORING default** (BLOG0310 · V1.3.23a to 23c): BoxBot Squint V08 walking in front of an Orange Julius floor filling the bottom third.
- **REC and the pop-out**
  - **Export size** (BLOG0307 · V1.3.19a): REC records at the orientation's export size (1920 × 1080, 1080 × 1080 or 1080 × 1920), 16 Mbps.
  - **Chip ranges** (BLOG0308, 0311 · V1.3.20a, 24a): Click a structure chip, Shift+click another: the span between is picked, rendered or looped; on CREATE it lasts until Esc or a plain chip click.
  - **SHOUT OUT in the recording** (BLOG0312 · V1.3.25a): With SHOUT OUT on, REC records the credits and the tagline as they show on the stage.
  - **Sharp pop-out** (BLOG0313 · V1.3.26a): While the pop-out is open the picture renders at the pop-out picture's size.
  - **Read-back gate** (BLOG0322 · V1.3.36a): The authoring overlay's GPU read-back runs only in AUTHORING and never while recording.
  - **Credit spacing in the recording** (BLOG0325 · V1.3.37a): Each recorded credit line is one run of text, single spaces at any export size.
- **AMU span tables** (BLOG0203 · V1.3.28a): The app works out a table per lane (section, segment, phrase, bar, pace) from the loaded AMU, for shaders to read at group 0 binding 2; the current bar, pace and segment index fill slots 5, 15 and 22. Rule R23.
- **AUTHORING**
  - **REF help** (BLOG0281 · V1.3.29a): REF gets its message-bar help.
  - **Roll at 100 %** (BLOG0316 · V1.3.30a): The roll opens on the whole song and keeps its % across track loads.
  - **Half-size tiles** (BLOG0317 · V1.3.31a): 24 object tiles across on a desktop, 12 on iPad.
  - **Rule R24** (BLOG0318 · V1.3.32a, 32b; open): Every animation moves on AMU and music time; exceptions only when agreed with the product owner and written into NOTES.
  - **Scroll lock** (BLOG0319 · V1.3.33a, 33b): A lock on the Visual : Authoring row keeps the picture in place while MUSIC and below scroll.
  - **Overlay above SHOUT OUT** (BLOG0320 · V1.3.34a): Grid, guides, points, REF and the size key draw above the scrim and the credits.
  - **GRID on by default** (BLOG0321 · V1.3.35a): The overlay draws only in AUTHORING.
- **Template skills discussion** (BLOG0287): Closed; the work moves to a Suite PM doc outside the Vizzie backlog.
- **Documentation V1.4.0** (BLOG0330 · V1.4.0): The doc changes of this roll are listed in BLOG0330.


---

## V1.3.0

Packages the V1.2 iteration line (V1.2.01a to V1.2.33a). Baseline V1.2.33a. The two Midi Fighter Twisters are remapped and finished on the hardware: Library on the top outer knob with master tempo on push and turn, Settings and AMU on the bottom row, every side button off, single and double push settled per knob, and the hardware-only bugs found and fixed (fast turns, crossed outputs, late AMU). SHOUT OUT shows song and shader credits on every stage. PERFORM gets deck level meters and DECK LOCK. A load onto a playing deck now stops it and loads the track stopped at 1.1.1. The authoring template gets the asset standard and the pipeline (asset, visualizer, scene, story) with Yobot Squint as its worked example.

- **Website: no MIDI request** (BLOG0245 · V1.2.01a): The MIDI layer starts only off the website, where PERFORM exists; the website never asks for MIDI access.
- **SHOUT OUT** (BLOG0251 · V1.2.06a to 06d): A Shaka button in the GLOBAL bar (CREATE, AUTHORING and PERFORM, one state) shows two credit lines bottom left of the stage, "Music: title · artist" and "Visual: title · author", one font, one colour, white at 70 %, fading over one beat. Off by default, not saved, no MIDI.
  - **On the PERFORM decks; OUT stacks** (BLOG0260 · V1.2.14a): Each deck canvas shows its own two lines; OUT lists a Music line for every deck with AUD up and a Visual line for every deck with VID up.
- **Deck level meters** (BLOG0264 · V1.2.20a): Two thin meters between the AUD knobs, Deck A left, Deck B right, no labels: the deck's level after AUD and its kill, green, yellow above −6 dB, red at 0 dB.
- **DECK LOCK** (BLOG0275 · V1.2.31a): A lock icon right of each PERFORM deck title, off by default, kept until clicked again. On, no track loads onto that deck while it plays (Twister, LIBRARY row, drag); shaders still load.
- **Loading onto a playing deck** (BLOG0277 · V1.2.33a): The deck stops and the new track loads stopped at 1.1.1, from any source. The song switch on QUANT (V1.0.21a) is no longer used: hot loading a playing deck could not be made reliable in the HTML app (BLOG0198 and BLOG0278 dropped).
- **LINK glides** (BLOG0256 · V1.2.11a): LINK on no longer waits for AUD to pass VID: VID glides to AUD on the next QUANT step over one beat, and AUD never moves.
- **KEY LOCK off by default** (BLOG0254 · V1.2.09a): Every deck opens with KEY LOCK off.
- **Midi Fighter Twisters** (BLOG0238 · V1.2.02a to 33a): signed off on the hardware.
  - **Map** (BLOG0246, 0247, 0254 · V1.2.02b, 03a, 09a): Library on MFA A1 / MFB D1, WF Cue beside the gains, Settings on MFA A4 / MFB D4, AMU on MFA B4 / MFB C4; MFB mirrors MFA.
  - **Drawers left alone** (BLOG0248, 0255 · V1.2.04a, 10a): Only the Library knob closes a mixer drawer; AMU and WF Cue close that deck's Settings drawer.
  - **Library** (BLOG0252, 0257, 0261, 0265, 0272, 0274 · V1.2.07a, 12a, 15a, 16a, 21a, 28a, 30a): The cursor moves over the list rows only; single push loads the track stopped; double push on a stopped deck loads and plays on the QUANT grid once the AMU and audio are in; push and turn rides the master tempo, 0.1 BPM per stop, endless; a 1 s hold resets the tempo.
  - **Settings knob** (BLOG0253, 0262, 0263, 0269, 0270 · V1.2.08a, 17a, 18a, 19a, 25a, 26a): A push opens the drawer with the cursor only; push arms a setting; double push resets the setting under the cursor, or all of them on the Settings button.
  - **EQ and FX** (BLOG0266 · V1.2.22a): A push on a closed drawer opens it without a kill.
  - **WF Cue** (BLOG0268, 0273 · V1.2.24a, 29a): Push and turn switches lane (section, segment, phrase); a cursor from the previous track is dropped on load.
  - **Video Gain** (BLOG0256 · V1.2.11a): Double push turns LINK on.
  - **Side buttons and banks** (BLOG0258, 0268 · V1.2.13a, 24a): Every side button does nothing; a unit slipped to bank 2 to 4 is sent back to bank 1 with its colours and rings.
  - **Knob position** (BLOG0267, 0271 · V1.2.23a, 27a): A knob back in stepping mode counts from its real position, and a fast turn no longer jumps after the recentre.
  - **Crossed outputs** (BLOG0276 · V1.2.32a): Two units with the same port name could get each other's output; the app sees it from the knob values and swaps them.
- **Asset shader standard** (BLOG0249 · V1.2.05a to 05f): Template rules R14, R15, R17, R18: the source decides 2D or 3D; one asset, one shader; a 3D asset's VIEW, ORBIT, TILT, LENS and SPIN on row 3 through `stdCam`; ASSET_BG #404040; the app flags background settings and missing ASSET_BG. AUTHORING opens on Yobot Squint, the worked example, with OBJECTS TOGGLE and CRYPTOMATTE wired; the grid follows the asset's camera in metres.
- **Pipeline: asset, visualizer, scene, story** (BLOG0250 · V1.2.05g to 05j): Rules R16 and R19 to R22; six views, origin at the bottom centre, metres, LENS 0 (orthographic) by default, ASSET_SUN; GRID draws the X axis in Barbie Pink and depth in Green Slime; REF shows a 1.8 m person; every asset opens at 50 % of the frame on a ground line 25 % up.
- **Documentation V1.3.0** (BLOG0279 · V1.3.0): The doc changes of this roll are listed in BLOG0279.

---

## V1.2.0

Packages the V1.1 iteration line (V1.1.01 to V1.1.09k). Baseline V1.1.09k. The audio core is checked and fixed (KEY LOCK phase lock and sound, load thump) with five calibration tests written down; PERFORM gets changed-from-default dots and Shift+click resets, the Settings drawer joins the keyboard flow, and two Midi Fighter Twisters play the PERFORM mixer by the Hardware Perform Map. V1.1.01 to V1.1.05 carry no letter; the line is lettered from V1.1.06a.

- **KEY LOCK: phase lock to the grid** (BLOG0226 · V1.1.01, 02): The time-stretch worklet reports its real read position every 8 blocks and the deck's pull to its clock works from that report, not from a prediction; a late start begins in place. KEY LOCK decks no longer drift.
- **Load thump** (BLOG0227 · V1.1.02): A new audio path starts at the deck's volume (one function, `deckVol`, at load and every frame), so a load onto a deck with its AUD down or killed is silent.
- **KEY LOCK sound** (BLOG0228 · V1.1.03): The splice match is normalised cross-correlation over 1024 samples, searched ±512; the echo and muddy kicks are gone, and it costs less CPU.
- **Audio calibration tests** (BLOG0229 · V1.2.0 documentation): Drift, two-deck phase, load thump (six cases), KEY LOCK kick fidelity and CPU, written as one spec and reported in every audio build's notes (C 3.6).
- **Header name: 75 characters** (BLOG0224 · V1.1.04): Typing stops at 75, a paste is trimmed, Enter keeps what is shown; the bar counts while typing.
- **Tagline** (BLOG0231 · V1.1.05): The power light makes the name and the tagline editable; the tagline follows the name's rules. Default "Music makes magic!".
- **EQ and FX: changed-from-default dots** (BLOG0232 · V1.1.06a): Four dots per button in the drawer's column order, dim at default, a steady glow when changed.
- **EQ and FX: Shift+click reset** (BLOG0234 · V1.1.06b): Left third Deck A, centre both, right third Deck B; Shift+Enter both; the drawer stays as it is.
- **Settings drawer: keyboard** (BLOG0236 · V1.1.07a): Every rack knob is a stop; the keys stay in the open drawer; Shift+arrows step a value (colour: the hue); Enter opens a colour wheel.
- **Settings button: dot and reset** (BLOG0237 · V1.1.08a): Wider, one purple dot that glows while a setting is off its default, Shift+click resets them all (not on Pocket Rave).
- **Midi Fighter Twisters on PERFORM** (BLOG0238 · V1.1.09a to 09k): Two Twisters on factory settings, bound by a knob push (left Deck A, right Deck B), every MIDI input read, not by name; rings set and coloured by the app, so the knobs carry on from its values. The Hardware Perform Map is blueprint sheet 12.
  - **Gains, EQ and FX** (BLOG0240 · V1.1.09a to 09d): Turn and push as the knobs on screen; an EQ or FX knob opens its drawer; the EQ rows follow the drawer (HIGH / BLUE, MID / GREEN, LOW / RED).
  - **Library** (BLOG0241 · V1.1.09e, 09f): One cursor for both knobs over the LIBRARY buttons and rows; push presses or loads to the knob's deck; one stop per 8 counts.
  - **WF Cue** (BLOG0242 · V1.1.09g to 09j): A section cursor in Orange Julius; push jumps on QUANT and the cursor stays as a cue point; a chip waiting for QUANT is filled Orange Julius (was a cyan outline).
  - **AMU Solo** (BLOG0243 · V1.1.09k): A cursor over the deck's buses and lanes; push solos, a double push clears.

---

## V1.1.0

Packages the V1.0 iteration line (V1.0.01a to V1.0.31d). Baseline V1.0.31d. CREATE and PERFORM split: three decks on one global layer (tempo, clock, QUANT, master bus), as Ableton's channels, and switching surface pauses the one left. One drop zone for the whole app feeds the LIBRARY, which gains SETS, a sort header and names from the MP3 tags and the shader's own metadata. PERFORM gets a master bus (ISOLATOR, MASTER, DSP), TRIM, LINK, automatic and hand-picked tempo master and song switches on QUANT. CUE on every deck. One keyboard flow for the whole UI. Pocket Rave gets a normal view modelled on compact AUTHORING.

- **One drop zone for the whole app** (BLOG0191 · V1.0.01a, 04a, 10a, 12a, 14a): Files and folders dropped anywhere, on any tab, show one overlay and go into the LIBRARY; the deck drop zones, CREATE's LIBRARY drop zone and PERFORM's MIXER column drop zone are gone (01a). On a one-deck tab with nothing playing the deck also loads the drop's alphabetically first song (with its AMU) and first shader (10a), and the LIBRARY returns to ALL (12a); while a song plays, or on PERFORM, a drop goes to the LIBRARY only (04a). Removing the MIXER column's drop zone also removed its positioning frame, so EQ, FX and MODE opened off to the left; restored in 14a.
- **LIBRARY: Clear** (BLOG0192 · V1.0.02a, 05a, 08a): One button empties the LIBRARY (tracks, covers, shaders, playlists); the decks keep what they have (02a). An X icon at the far right of the header (05a, 08a).
- **LIBRARY: sets** (BLOG0193 · V1.0.03a, 05a to 09a, 11a, 16a, 17a, 19a): A dropped .m3u8 becomes a set named for its `#PLAYLIST:` line or its file name (03a). After a drop-down (05a) and a drawer (06a), SETS became a filter like the others: ALL · MUSIC · VISUALS · SETS · X, set rows with found/total, double-click or Enter applies a set (MUSIC, in the set's order) and again turns it off; SHADERS renamed VISUALS; QUEUE and the PLAYLIST drawer removed (16a). Sets in alphabetical order (08a); a drop applies no set (10a); the set button keeps one size (11a); W A S D and arrows through the header and list on PERFORM (07a, 09a, 17a); the message bar names the sets a drop added (19a).
- **Shader loads wait for QUANT** (BLOG0194 · V1.0.13a): With music playing a shader load (LIBRARY, picker, drop) swaps on the next QUANT step, as a song start does; nothing playing or QUANT None, at once. Apply in a Code view stays immediate.
- **Mixer: VID starts at 0** (BLOG0195 · V1.0.15a): Both VID encoders open at 0%, as AUD; OUT is black on open. Double-click returns VID to 0%.
- **EQ drawer: TRIM** (BLOG0196 · V1.0.18a): A TRIM knob at the top of each EQ column, as on an Ecler mixer: audio TRIM is the deck's input gain before the EQ (−15 to +15 dB), visual TRIM one gain on the whole picture before RGB (off to ×1.33). The drawer's knob rules and the W A S D grid include it.
- **Master bus: ISOLATOR, MASTER, DSP** (BLOG0180, BLOG0181, BLOG0197 · V1.0.20a): Both decks feed one bus: ISOLATOR → MASTER → DSP compressor → speakers. ISOLATOR (LOW · MID · HIGH, 250 Hz and 2.5 kHz Linkwitz-Riley, full kill to +6 dB) in the MIXER header; MASTER, a dB field at the global strip's right end; DSP, a button after it with Dojo V5.9.0's compressor panel (presets Off, Gentle, Medium, Aggressive, Limiter; THRESH, RATIO, OUTPUT, GR bar), starting on Limiter. PERFORM only; elsewhere every stage is neutral.
- **Song switch on a playing deck, on QUANT** (BLOG0198 · V1.0.21a): A LIBRARY track loaded onto a playing deck no longer stops it: the new track loads in the background, then on the next QUANT step the old song stops and the new one starts from its bar 1 at the master tempo. A second load replaces a waiting one; PLAY cancels it.
- **Pocket Rave normal view** (BLOG0199 · V1.0.22a to 22h): A tap on the header from full frame opens a view modelled on compact AUTHORING, full width (22a to 22c): VISUAL (Settings, REC), the 16:9 canvas in AUTHORING's grey frame (22d), MUSIC with the 40 px cover and waveform, MUSIC UNDERSTANDING lane buttons and the roll, the status line, version and PLUR. GLOBAL removed (22e), the transport row removed, tap the canvas to play (22f), spacing set to 10 px around headers (22g), the orientation button removed and the instrument lanes 25% lower, roll 144 px (22h). The roll shows the structure and instrument lanes only (22c).
- **Compact AUTHORING: stage keeps 16:9 height** (BLOG0204 · V1.0.23a): The compact stage box is 16:9 of its width in every orientation; 1:1 and 9:16 sit centred in it, so nothing under it jumps.
- **LIBRARY: names from the MP3 tags, sort header** (BLOG0206 · V1.0.24a, 24b, 24c): One rule everywhere: the ID3 title · artist, else the file name. TITLE, ARTIST, BPM and KEY columns under a sort header on CREATE and PERFORM, default TITLE A to Z, alphanumeric; a set keeps its own order (24a). Arrow keys show the row in the message bar (24b) and win over a resting mouse (24c). Workflow §2.13, one behaviour, one code path.
- **W A S D in CREATE's LIBRARY** (BLOG0207 · V1.0.25a, 28a): One LIBRARY key handler for CREATE and PERFORM, on the website too (25a); folded into the app-wide keyboard flow (28a).
- **Shader metadata** (BLOG0208 · V1.0.26a): `// @title`, `// @author`, `// @type`, `// @desc` under a .wgsl's first line name the shader everywhere; without `@title`, the file name minus prefix and `_V##`. VISUALS columns TITLE · AUTHOR · VER · TYPE. RULES R16.
- **Template: new shaders start named right** (BLOG0209 · V1.0.27a): The default scene carries the four metadata lines; R16 says to write them when the shader is made, and gives the file-name rule `OMS_Vizzie_Shader_<Name>_V##`.
- **Keyboard: one flow for the whole UI** (BLOG0210 · V1.0.28a, 29b, 30b, 30c, 30d): W A S D, Tab and the arrows move over the same stops on CREATE, PERFORM and AUTHORING, the tab bar and AMU lanes included; Enter is on / off everywhere; one cyan focus ring (28a). Values move with Shift+arrows; TEMPO is a stop (29b). LIBRARY list: A / ← Deck A, D / → Deck B; Enter on CREATE loads (30b). PERFORM: Shift+A / Shift+B / Shift+M into Deck A, Deck B, the mixer; the deck headers' buttons are mouse only (30c). Shift+L into the LIBRARY on CREATE and PERFORM (30d).
- **Mixer: LINK per deck** (BLOG0178 · V1.0.29a): A chain icon between each deck's encoders. Linked, AUD leads: VID waits until AUD reaches it, then follows; moving VID unlinks.
- **Tempo master** (BLOG0215 · V1.0.30a, 30e): A load sets the tempo only when nothing else on its surface plays and the deck is the master, so a playing deck is never retempoed by another's load. A master that stops, or whose AUD goes to 0 or is killed, hands MASTER to a playing deck that is up; with nothing playing, the deck up in the mix. Click a deck's MASTER to pick it by hand until the next start, stop or AUD change. The tempo never changes on a handover.
- **PERFORM waveform repaints on a new track** (BLOG0216 · V1.0.30f): The waveform cache now redraws when the deck's track changes; PERFORM's decks had kept their first track's picture.
- **Mixer LINK on by default** (BLOG0217 · V1.0.30g): Both decks' LINK starts on.
- **CUE** (BLOG0218 · V1.0.30h): A CUE button right of PLAY / PAUSE on CREATE and each PERFORM deck: back to the start of the track, on QUANT while playing, at once when paused.
- **CREATE and PERFORM split** (BLOG0219 · V1.0.30i): CREATE (with AUTHORING and Pocket Rave) has its own deck; PERFORM has its own Deck A and Deck B. A load, PLAY, CUE, shader or FX on one surface never touches the other. Switching between them pauses the surface left. MASTER, QUANT and the LIBRARY's on-deck marks use the open surface's decks; the tempo stays one value for the app. An optional link between the two is parked (BLOG0220).
- **Help texts match the keys** (BLOG0221 · V1.0.31a): Every value control's hover help names Shift+arrows (the mixer encoders, the EQ, RGB and TRIM knobs, the FX effect box, TEMPO, QUANT, MASTER, zoom), as the keys work since V1.0.29b. The deck, stage and MUSIC hints say drop files anywhere, into the LIBRARY (the deck drop zones went in V1.0.01a).
- **Keyboard: drawer grid, decks top to bottom** (BLOG0222 · V1.0.31b, 31c, 31d): With EQ, FX or MODE open, W A S D and the arrows stay in the drawer's grid; only W from its top row leaves, to the strip; S from a visual TRIM had jumped to the deck's SOLO or PLAY (31b). W / S take a control straight below or above first, the nearest row first: PLAY → the RHYTHM bus bar, not the beat chip under it, and on Deck B not the LIBRARY (31c); of a row under the selected control, its first, leftmost: a bus bar → its first chip (31d).

---

## V1.0.0

Packages the V0.11 iteration line (V0.11.01a to V0.11.21e). Baseline V0.11.21e. Shaders get their own settings: uniform contract V0.5.0A adds a settings block, a shader declares its settings in the `.wgsl`, and the Settings drawer sets them live on every stage; Export in every Code view writes a tuned look as the shader's next version. PERFORM gains the EQ drawer (audio EQ and RGB per deck), sixteen video mix modes, one kill rule for every knob and W A S D through the MIXER column. AUTHORING takes CREATE's chips, music row and roll, and the control rules are written down as design system rules.

- **PERFORM: EQ drawer, audio EQ and RGB per deck** (BLOG0137 · V0.11.13a, 14a to 14e, 15a, 15b): The EQ button in the panel strip is live and slides its drawer over the LIBRARY, as FX does. Per deck HIGH, MID, LOW on the audio: high shelf 13 kHz, bell 1 kHz, low shelf 70 Hz, −26 dB to +6 dB, before the deck's FX rack; PERFORM only, CREATE plays without it (13a). RGB, Dojo's visual EQ: BLUE, GREEN, RED, a gain on each colour channel of the deck's picture after its visual FX, from off through ×1.00 to ×1.33 (14a). Four outlined columns, A RGB, A EQ | B EQ, B RGB, visual outside and audio inside as the mixer, no DECK A / DECK B header (14a); spacing settled in 14b to 14d: 9 px from the strip, sides and bottom, 8 px inside each column. The FX drawer re-laid the same way: A VFX, A AFX | B AFX, B VFX (14e). One kill rule on every EQ and FX knob, CREATE's FX panel included: click selects, Enter kills or restores (FX on QUANT, EQ and RGB at once), Tab steps to the next, double-click returns to the default; a killed knob dims (15a). Labels without the deck letter; the message bar names the deck (15b).
- **Authoring preview bindings out of group 0** (BLOG0161 · V0.11.01a): The authoring preview's object mask, overlay probe and CRYPTOMATTE move from `@group(0)` to `@group(3)`, in the preview's copy of the WGSL only; group 0 is left to the contract. AUTHORING renders as before.
- **Settings binding: the shader's own uniform block** (BLOG0162 · V0.11.02a): Uniform contract V0.4.0D → V0.5.0A. Binding 1, `@group(0) @binding(1) var<uniform> settings: array<vec4<f32>, 16>`: 64 floats belonging to the shader, one block per deck (CREATE and each PERFORM deck). Binding 0 is unchanged; shaders on binding 0 only run unchanged.
- **Settings declaration in the .wgsl** (BLOG0163 · V0.11.03a): Comment lines, so the shader compiles as it is: `// @setting NAME settings[N].c min max step default | help` for a number, `// @setting NAME settings[N].xyz color r g b | help` for a colour. Read when the shader compiles on any deck; the deck's block takes the defaults; values kept across an edit when name, type and place match; a bad line is skipped and named in the message bar.
- **SETTINGS drawer** (BLOG0164 · V0.11.04a, 04b): A Settings button on every stage whose shader declares settings: the Visual header on AUTHORING and the VISUALS header on CREATE (04a), each PERFORM deck's header right of MASTER (04b). One shared drawer built from the declaration, with encoders, fields and the colour wheel; a change goes straight into the deck's settings block, no recompile. Laid out as a fixed rack in BLOG0176.
- **Settings: keeping a look** (BLOG0165 · V0.11.05a): Code's Copy wrote the current values in as the `// @setting` defaults. Replaced by Export (BLOG0174, BLOG0175); Copy is a plain copy again.
- **AUTHORING: Music Understanding encoders become the standard chips** (BLOG0172 · V0.11.10a): AUTHORING's encoders are gone; the twelve lanes are chips and the six buses thin colour bars, as on CREATE and PERFORM: click a chip to solo the lane, a bus bar to solo the group, SOLO clears. Lane gains stay at full, so shaders get the same values on every surface.
- **Metal inserts run to the top** (BLOG0173 · V0.11.06a): The metal inserts on the wood panels' inner edges draw above the Moogerfooger strip and run from the top of the window to the bottom; the strip had covered their top 26 px.
- **Settings: Export** (BLOG0174 · V0.11.08a, 09b, 09f): Keeping a look became Save in the drawer (08a), named Export (09b), then moved out of the drawer into the Code views (09f). Export downloads the shader to Downloads as the next version (`_V11` → `_V12`; a name without a version gets `_V01`), the current settings as its defaults; the deck then holds that version. RULES R13 says so.
- **Code on PERFORM decks; Export in every Code view** (BLOG0175 · V0.11.09a, 09b, 09f): Each PERFORM deck header has `</> Code` left of Settings, opening CREATE's Code view over its stage for that deck's shader: Apply, Copy, Export (09a; label 09f). Every Code view (AUTHORING, CREATE, each PERFORM deck) has Export after Copy (09a, named 09b).
- **Settings drawer: a fixed rack of 32 slots** (BLOG0176 · V0.11.09c to 09g, 11a, 12a): The drawer is a fixed rack, the same on every stage: a 36 px encoder, the name and a value box per slot, unused slots empty and dashed (09c, 16 slots). On CREATE it slides out of the stage's left edge over the MUSIC column, Music Understanding left uncovered; AUTHORING and PERFORM slide down (09d; first open fixed in 09e). No Export in the drawer (09f). Empty value boxes fit narrow columns (09g, 11a). 32 slots in 4 rows of 8: settings in the standard area first, a shader's own from a fresh row (12a).
- **Template standard settings** (BLOG0177 · V0.11.11a, 12a): The template's default scene declares and uses fourteen standard settings in settings[0] to settings[3]: row 1 SCALE, ROTATION, OFFSET_X, OFFSET_Y, PIVOT_X, PIVOT_Y, TILE, TIME_OFFSET; row 2 SPEED, REACT, HUE, SATURATION, VALUE, CONTRAST (eight in 11a, six added in 12a). A shader's own settings start at settings[4], on row 3. RULES R13 names them: "give me the defaults" means these.
- **Panel strip order: EQ · FX · MODE** (BLOG0182 · V0.11.14b): PERFORM's panel strip reads EQ · FX · MODE, left to right (was MODE · FX · EQ).
- **AUTHORING music row and roll as CREATE's** (BLOG0183 · V0.11.16a): Cover 40 px square and waveform 40 px high (were 80); the piano roll opens horizontal at 120 px high, vertical 75 px on the orientation button.
- **Video mix modes (OUT)** (BLOG0184 · V0.11.17a to 17e): The MODE drawer sets how OUT combines the decks: sixteen modes in four rows, one row per build (17a to 17d), MIX NAM ADD SCRN / MULT OVER DIFF LUMA / DARK SOFT EXCL INVL / SUB DODGE BURN COLOR. Click or Enter picks; the change is instant; the full name in the message bar. CUT is gone: a VID at 0 is the cut (17a). Buttons in the strip's small-button style with short labels (17e).
- **PERFORM spacing: centre column and outer gaps** (BLOG0185 · V0.11.18a, 18b): The centre column 24 px wider, the gaps either side 12 px, the decks unchanged (18a). PERFORM 9 px from the app frame each side (was 18); the other tabs keep 18 px (18b).
- **Mixer encoders: values, dB, kill rule** (BLOG0186 · V0.11.19a, 19b, 21a to 21e): The four mixer encoders are 36 px knobs alone, with no label and no value under them; the level shows in the message bar, VID in %, AUD in dB with an audio taper (12 o'clock −12 dB). They follow the drawers' rule: click selects, Enter kills or restores, double-click returns to the default (19b). Outlined modules and value boxes (19a) and smaller sizes (21a to 21d) were removed in 21e, giving the LIBRARY and the drawers the room.
- **W A S D: the MIXER column as one grid** (BLOG0187 · V0.11.20a to 20d): W A S D move by direction through the encoders, the EQ · FX · MODE strip and the open drawer (20a, 20c). Enter on the strip opens or closes its drawer; Escape in a drawer goes to its lit button (20c). Tab from a strip button goes into the open drawer (20b). M on PERFORM selects A VID (20d). Arrows still change values.
- **Design system: control colours, modules, values, keys** (BLOG0188 · V0.11.20e): Selected and active rings take the control's domain colour: purple #B24DFF on visual controls (VID, VFX, RGB, the Settings rack, the mix modes), cyan #00d4ff on audio (AUD, AFX, EQ); the strip buttons show a cyan ring from the keyboard. The control rules settled in V0.11.13a to 21e (domain colours, knob modules, values in their unit, one knob behaviour, keys, small buttons, PERFORM spacing) are written down as design system rules.
- **Deliverables: F, the blueprints** (BLOG0189 · V1.0.0): The blueprints ship with the release as F: `OMS_Vizzie_Beta_V1_0_0_F_Blueprints.html`, the editable source (ten sheets, one per page, fonts embedded), and `OMS_Vizzie_Beta_V1_0_0_F_Blueprints.pdf`, printed from it. Published from V1.0.0 on.

---

## V0.11.0

Packages the V0.10 iteration line (V0.10.01a to V0.10.12b). Baseline V0.10.12b. CREATE becomes the music-and-visuals surface: the LIBRARY always open with the website's demo playlists, FX with music and visual effects, PLAY NEXT, CONTINUOUS PLAY and SHUFFLE, and a full-width Music Understanding. Authoring moves to its own tab and LET'S DO THIS to a HELP tab. The music plays on iPhone and iPad. The Moogerfooger strip frames the main app, and the app takes the product owner's key colours.

- **CREATE: music FX** (BLOG0144 · V0.10.01a, 01b, 07b, 07c): An FX button in the controls row opens a drawer that slides down out of the row; AFX1 over AFX2 as on the mixer (01b); deck A's slots, shared with PERFORM; the music FX play on CREATE, AUTHORING plays dry; a mode or surface switch closes the drawer (01a). Hover help on the drawer's knobs and labels (07b). Click = kill, double-click = reset to the default, on CREATE and PERFORM (07c).
- **CREATE: visual FX** (BLOG0145 · V0.10.02a, 07b, 07c): VFX1 / VFX2 to the right of AFX1 / AFX2; the effect shows on CREATE's stage, in Pop Out and in REC; one visual FX chain shared with PERFORM.
- **CREATE: LIBRARY** (BLOG0146 · V0.10.03a, 06a, 07a, 07g): The same LIBRARY as PERFORM's on CREATE, its own drop zone; on the website the published set is listed on open and an MP3 is fetched only when loaded (03a). Double-click a row to load it (06a); a track double-clicked loads and plays from the top (07a); timed per row so a double tap works on iPad (07g).
- **Demo Playlists** (BLOG0147 · V0.10.04a, 05b, 07g): `./examples/library.json` lists the website's playlists; each is a filter button after SHADERS in capitals (BIG WHEEL ENERGY), showing its tracks in its order and naming them from its `#EXTINF` lines (04a); 'Title · Artist', title first (05b). The website's AMU files are fetched only when their track loads, which fixed the slow page on iPad (07g). The Big Wheel Energy set (12 tracks with AMU) is published in `examples/`.
- **CREATE headers: MUSIC and VISUALS** (BLOG0148 · V0.10.05a): The left header reads MUSIC; a VISUALS header over the stage holds Code, Pop Out, orientation and REC; the large piano roll is gone from CREATE; the word PUBLIC is gone.
- **CREATE: PLAY NEXT, CONTINUOUS PLAY and SHUFFLE** (BLOG0149 · V0.10.06a, 06b): Three icons after the roll orientation button, help on hover. PLAY NEXT plays the next track in the LIBRARY list now; CONTINUOUS PLAY plays the next at a track's end; SHUFFLE puts the list in a random order, the playing track first, and play follows it (06b).
- **LET'S DO THIS** (BLOG0150 · V0.10.07a, 07e, 07f): The large Music Understanding section is gone from CREATE (07a); the product owner's lines in two outlined modules, 15px (07e, 07f); moved to the HELP tab in V0.10.10a (BLOG0154).
- **iPhone and iPad: music plays on tap** (BLOG0151 · V0.10.07d): Safari's audio session set to playback, so silent mode does not mute it; the first tap plays a silent sample, which unlocks the audio.
- **AUTHORING tab; GLOBAL header** (BLOG0152 · V0.10.08a, 08b): Tabs CREATE, PERFORM, AUTHORING, ABOUT, LEARN (08b); AUTHORING is the authoring surface, off-site only, opening first off-site; the header over the global strip reads GLOBAL and switches nothing (08a).
- **CREATE: LIBRARY always open; Music Understanding full width** (BLOG0153 · V0.10.09a, 09b, 10a, 10b): The LIBRARY is its own module under the controls row with a 'Library' header (09b); Music Understanding (chips and roll) is a full-width section (09a) filling the page down to the bottom, at least 160 px, with no page scroll (10a); the LIBRARY's surround matches PERFORM's (10b).
- **HELP tab** (BLOG0154 · V0.10.10a): LET'S DO THIS on its own tab before ABOUT.
- **SOLO and the roll zoom on the Music Understanding header** (BLOG0155 · V0.10.10c, 10d): On CREATE both sit at the far right of the header, zoom just left of SOLO; AUTHORING keeps them in the controls row.
- **Code review loose ends** (BLOG0156 · V0.10.10e): A drop on CREATE's LIBRARY adds to the LIBRARY (the deck's drop zone had taken it since 09b); the hidden LIBRARY button and drawer removed; CREATE no longer paints the hidden large Music Understanding; stale header-switch CSS and comments removed.
- **The Moogerfooger strip on the main app** (BLOG0157 · V0.10.11a): The strip (red power light, five jacks) frames the main app on every tab, on the website and off it; a tap on it does nothing there.
- **Power light: rename the header** (BLOG0158 · V0.10.11b, 11c): A tap on the power light retypes the ONEMANSHYO header for the session: Enter keeps, Esc cancels, empty restores, 24 characters (11b was a long press; 11c a tap).
- **Design System colours** (BLOG0159 · V0.10.12a, 12b): the product owner's key colours: Purple People Eater, Barbie Pink, Green Slime, Yellow Man, Orange Julius, Goblin White, Red Hots; one shade of each in the app (12a). Buses RHYTHM Red Hots, STRUCTURE Orange Julius, KEY Yellow Man, PACE Green Slime, INSTRUMENTS Purple People Eater; every lane takes its bus colour, beat Goblin White (12b).

---

## V0.10.0

Packages the V0.9 iteration line (V0.9.01a to V0.9.24a). Baseline V0.9.24a. QUANT governs every cue and PLAY on both tabs, LOOP returns as a musical loop, REC renders from the playhead or a picked chip, and PERFORM (off-site) gains master PLAY, the LIBRARY with playlist QUEUE, and the FX panel with music and visual effects. The Message System is closed: its every message and every key are documented as tables.

- **PUBLIC CREATE: slim music row and mini Music Understanding** (BLOG0118 · V0.9.01a, 02a, 03a): The music row fixed at 40 px (cover 40 × 40) and a mini Music Understanding (lanes and a roll on deck A, opening at 25 %, horizontal) in the left column, without scrolling (01a). Order as the PERFORM deck: music row, controls row, mini; two rolls share CREATE's zoom field and orientation button, the active one by mode, each keeping its own zoom (02a). The PUBLIC cover no longer flips; the static song info panel is retired in PUBLIC for the one-line ticker (03a).
- **QUANT on every cue and PLAY, every tab** (BLOG0119, BLOG0120, BLOG0121 · V0.9.04a): A cue waits for QUANT whenever its deck plays and QUANT is not None, one deck or two; PLAY waits whenever another deck plays. A waveform click is a cue on QUANT; a drag of 4 px or more scrubs. CREATE's global strip reads TEMPO · QUANT · position, with the one shared QUANT value.
- **Cover and waveform: one behaviour** (BLOG0123 · V0.9.05a): The song info line always scrolls, on every deck and both CREATE modes. A cover tap toggles it and it stays until tapped again: the click-elsewhere and Esc closes are removed, and mode switches and track loads leave it as set. Pocket Rave's song card follows the same rule.
- **Musical LOOP** (BLOG0124 · V0.9.06a, 08a): LOOP back on every deck view, after PLAY. On, the whole track loops; a chip click (on QUANT) loops that chip's span; the lit chip again returns to the whole track; LOOP off lets play run past the chip. With LOOP on and the deck stopped, a chip click moves the playhead to it and it becomes the loop on PLAY (06a). The looped or picked chip is lit solid cyan (08a).
- **REC from the playhead; picked chip** (BLOG0125 · V0.9.07a): REC starts at the playhead, no jump to the start. A chip clicked while stopped is picked: REC records exactly that chip and stops (LOOP off), or loops it until REC is pressed (LOOP on). No pick: to the track end (LOOP off) or across the wraps (LOOP on).
- **Library and loading to decks** (BLOG0080 · V0.9.09a, 11a, 12a, 18a to 21a): The MIXER column is a drop zone for files and folders; tracks pair each audio file with its AMU JSON (audio or JSON alone left out), shaders keep the highest `_V##`, one summary message (09a). Folders read through File System Access handles first, which work on `file://` (11a). Entries: click = select and focus, ↑ / ↓ select, ← Deck A, → Deck B, Delete removes; drag onto a deck loads (12a). The QUEUE placeholder removed; the LIBRARY fills the column (18a). No text inside the empty list (19a). Help = name + keys only (20a). Filters ALL · MUSIC · SHADERS (21a).
- **Deck drop: one file of each type** (BLOG0126 · V0.9.10a): A deck takes the first file of each type in a drop and ignores the rest, counted in the message.
- **Master PLAY / PAUSE** (BLOG0128 · V0.9.13a): A master transport in PERFORM's strip, as Ableton's Space: pauses every playing deck and resumes them from the same spot with the master grid restored; no QUANT wait. Space on PERFORM calls it.
- **Drop-zone hint: one standard** (BLOG0129 · V0.9.14a, 15a): One small centred hint on every drop zone, the types one per line (14a); one text, "Drop files", and folders accepted on every drop zone, decks included (15a).
- **Cover image, the fourth drop type** (BLOG0130 · V0.9.16a): A square image dropped on a deck becomes its cover, over the packed and ID3 art, until another track loads. In the LIBRARY an image pairs with the track of the same name.
- **Mini players: lane chips** (BLOG0131 · V0.9.17a): PERFORM decks and PUBLIC CREATE show each lane as a chip (click = solo) instead of an encoder; lane gains stay at full, so shaders get the same values. AUTHORING keeps the full section.
- **PERFORM FX panel and music FX** (BLOG0135 · V0.9.22a to 22d, 22f, 22g): Per deck AFX1 / AFX2 on PERFORM: Filter, Washout, Dubby, Delay, Reverb, Flanger, Phaser, Bitcrush; tempo-timed on TEMPO and QUANT; kills on QUANT; session only (22a). A panel strip MODE · FX · EQ under the MIXER; the panel slides down out of the strip as a drawer over the LIBRARY, which is left as it is (22b to 22d). The MIXER column as three bordered modules of one width: MIXER, panel strip, LIBRARY (22f, 22g). (22e was a test, undone.)
- **Visual FX** (BLOG0136 · V0.9.22h): VFX1 / VFX2 per deck as a WGSL post pass on the deck's picture, seen on its stage and in OUT: RGB Split, Feedback, Glitch, Pixelate, Scanlines, Mirror, Kaleidoscope, VHS, Shake, Tone, Tile, Rotate, Zoom; defaults RGB Split and Feedback.
- **Playlist QUEUE** (BLOG0138 · V0.9.23a, 23b): An `.m3u8` dropped with the music, in either order: QUEUE shows the library in the playlist's order, combined with the filters; matched by path, then file name; a second playlist replaces the first; held for the session (23a). An `.m3u8` typed `audio/x-mpegurl` on macOS is no longer read as audio (23b).
- **Branding** (BLOG0140 · V0.9.24a): Tagline "Music drives the vision ;)". The Yobot icon is removed from the header and Pocket Rave (its embedded image had been corrupt since V0.6.01a); Squint stays in the shaders.
- **Message System closed** (BLOG0100, BLOG0141, BLOG0142): Hover help stopping after a click in Chrome was traced to a Chrome extension in one profile; no code change. Every message and its wording documented as a table (E 9).
- **Keyboard table** (BLOG0127): Every key documented as a table (E 10, C 11).
- **Song switching** (BLOG0066): A new track dropped on a playing deck switches to it.

---

## V0.9.0

Packages the V0.8 iteration line (V0.8.01a to V0.8.50a). Baseline V0.8.50a. PERFORM arrives (off-site, in development): two decks and a mixer on the one master clock, with QUANT, the tempo master and a global strip. CREATE takes the same deck controls, strip and design-system rules. The Message System core is built but parked.

- **PERFORM tab** (BLOG0064 · V0.8.03a, 35a): Off-site only while in development. DECK A | MIXER | DECK B fitted to the window. Deck A is the CREATE deck; deck B is a second deck on the master clock with its own stage, shader, waveform, transport, lanes and roll. Tab order CREATE, PERFORM, ABOUT, LEARN; CREATE opens (35a).
- **Deck controls as one code** (BLOG0075 · V0.8.06a, 07a to 07e, 08a): One deck-controls module (lanes, transport buttons and state, waveform draw and seek, drops, pickers, shader load, deck info) used by CREATE, both PERFORM decks and Pocket Rave's pickers; the per-view copies deleted (07a). The PERFORM rolls take CREATE's scrub and cue (06a). One drop zone per deck, the whole deck, each file read by its type, one to three at once (07b, 07c), with a drop layer over the deck naming what drops there (07d). Roll zoom, orientation and the double-tap loaders on every deck (07e). Every deck opens paused with LOOP off on every surface (08a).
- **PERFORM layout** (BLOG0075 · V0.8.14a, 17a to 27a, 29a to 34a, 37a): Each deck is a thin-line module: header DECK | KEY LOCK | MASTER; the stage in the standard line; a 40 px row with the cover and waveform, the song info on one scrolling line over the waveform, which stays usable under it; a row PLAY | zoom | orientation | position .... SOLO; the Music Understanding lanes with their group buses, without labels (the coloured knob is the lane, buses are thin colour bars, solo shows on the knob); the roll below. No Code, REC, CUE or LOOP on PERFORM. Buttons hug their labels in the small-button style, PLAY / PAUSE keeps one width, MASTER is a standard toggle, one 8 px gap between controls. The roll zoom is a field in five steps, 0 to 100; rolls open at 25 %, horizontal.
- **KEY LOCK on by default** (BLOG0075 · V0.8.28a): Every deck opens with KEY LOCK on.
- **Cover art on PERFORM decks** (BLOG0075 · V0.8.32a): Fix: the ID3 picture is copied before decoding, which detached the buffer and left PERFORM decks without cover art.
- **CREATE parity with PERFORM** (BLOG0075 · V0.8.39a, 41a to 43a, 47a, 49a): The one-line song info on CREATE (39a). Header "Music Understanding" with its controls moved to the row; zoom as the field; LOOP removed from every deck (41a). Buttons hug their labels, 8 px gaps throughout CREATE (42a). Row PLAY | KEY LOCK | zoom | orientation .... SOLO (43a). The position box to the global strip in both modes (47a). Zoom fields centred as standard fields (49a).
- **CREATE public layout** (BLOG0075 · V0.8.45a, 46a, 50a): The public layout is its own layout: the static song info panel (45a); the position in the global strip (46a); the authoring controls row under the music in place of its own big transport, the cover and waveform taking the freed height (50a).
- **Global strip** (BLOG0096 · V0.8.10a, 12a, 15a, 40a, 44a, 48a): A thin strip across the top, as Ableton's top bar, for set-and-leave settings (10a). Bare fields, no labels, no − / +, no % (12a). TEMPO ← / → for the decimals (15a). The same strip on CREATE with TEMPO and the position (40a); the public layout fixed after 40a by finding its rows by label (44a). PERFORM's master position (48a).
- **QUANT** (BLOG0078, BLOG0094 · V0.8.09a to 09c, 13a): A per-deck SYNC / QUANT strip first (09a), then one master QUANT value in music time: each deck lands its own AMU point on the master's step; forward only; acts only where decks are mixed; a lone deck leads the master grid (09c). Values cut to None, 1/4, 1/2, 1 Bar, 2 Bars, 4 Bars, 8 Bars (13a). Fix: a seek or load on one deck no longer stalls another (09b).
- **Tempo master** (BLOG0079, BLOG0095 · V0.8.11a): The playing deck sets the tempo, as Traktor AUTO / CDJ master; the tempo range and double-click follow the master deck; a MASTER indicator per PERFORM deck.
- **OUT and mixer encoders** (BLOG0076, BLOG0077 · V0.8.04a, 05a, 05b, 36a, 38a): Each deck renders into its own texture; OUT blends them at the VID strengths (04a). Four encoders A VID, A AUD, B AUD, B VID; AUD = deck volume (05a). VID in the visual-domain purple #aa00ff (05b). The Pop Out placeholder removed (36a). VID encoders open at 12 o'clock (38a).
- **Message System core** (BLOG0100 · V0.8.16a, 16b, 16c): `showMessage` as Dojo's, hover help on every control and label from one table, idle = empty bar, per-element hover binding. Parked: hover help stops showing in Chrome after switching to PERFORM.
- **REC renders the track; arrangement position** (BLOG0092 · V0.8.01a, 01b): REC on a paused deck renders the track from its start to its end; the position box in bars.beats.sixteenths with four places for the bar.
- **Default scene: Squint size** (BLOG0093 · V0.8.02a): Yobot Squint sized as in HalloweenBounceFeatSquint V60 at 16:9.

---

## V0.8.0

Packages the V0.7 iteration line (V0.7.01a to V0.7.06b). Baseline V0.7.06b. The deck becomes a component on one master clock, a track's AMU JSON can be loaded, and the authoring template gains the camera grid, the music-time rule and the authoring pack.

- **Authoring pack** (BLOG0090 · V0.7.06a, 06b): The shader HTML can pack the song it is authored against: per-shader slots `TRACK_INFO`, `TRACK_MP3`, `TRACK_COVER` beside the AMU (empty in the template = Ain't No Trick). A packed MP3 and cover load on open from anywhere, so the song survives every iteration and the file can be sent as one; the `.wgsl` stays lean. RULES R12 tells the author how. The artist and year that were hard-coded in app code now come from `TRACK_INFO`.
- **Template states music time first** (BLOG0091 · V0.7.05a): RULES R11, listed first, and a MUSIC TIME line at the top of TECHNICAL: positions are bar.beat (62.1 = bar 62, beat 1), lengths in bars or beats, never seconds; bar.beat B.N = beat (B − 1) × 4 + (N − 1) in `vizzie.time`.
- **Load a track's AMU JSON** (BLOG0073 · V0.7.04a): Drop a Sozo Sidecar v2 `.json` on the music row, or pick it with the MP3 picker: it is converted to the compact AMU and the deck switches to that track (warp map, lanes, roll, readout; playhead to the start; TEMPO to the track's BPM). Audio and AMU load in either order; a length mismatch between them is reported. The readout's key comes from the track (it was a fixed E).
- **Authoring grid follows the shader camera** (BLOG0089 · V0.7.03a): World units are always metres and framing is the camera's job (RULES R10). A shader declares its camera in `OV_PRELUDE` (`ov_origin`, `ov_m`), with or without guides, and the grid steps with it: major = the largest power of ten not above the frame height, minor = a tenth (2 m frame: 1 m / 10 cm; 20 cm: 10 cm / 1 cm). A corner label names the step.
- **Two decks from one deck code** (BLOG0074 · V0.7.02a): `MASTER`, the master music clock (beat, tempo), is split from `makeDeck`, one track on that clock (its AMU, warp map, position in its own beats, audio engine, KEY LOCK, lane knobs and solos, play and loop). CREATE shows deck A; a second deck runs on the same clock and is steered the same way (tested headless). No visible change.
- **KEY LOCK as its own button** (BLOG0088 · V0.7.01a): KEY LOCK leaves the TEMPO module and becomes a transport button in LOOP's toggle style, as on Pioneer hardware. Transport order: PLAY · LOOP · KEY LOCK · TEMPO. The TEMPO tile keeps three rows with even space above and below.

---

## V0.7.0

Packages the V0.6 iteration line (V0.6.01a to V0.6.22a). Baseline V0.6.22a. CREATE becomes one app with PUBLIC and AUTHORING modes and carries the shader authoring template; the music clock moves to bars and beats; the deck plays through Web Audio with TEMPO and KEY LOCK.

- **Default scene: AMU test tunnel + Yobot Squint** (BLOG0087 · V0.6.16a): The template's default scene is the AMU test tunnel as the background, every lane drawn and gated by its knob, with Yobot Squint as seven objects on top. Its motion rates were restated per beat in V0.6.22a.
- **`vizzie.time` in cumulative beats** (BLOG0072 · V0.6.22a): Slot 13 carries the master clock's beat count (beat 0 = the first AMU beat) instead of song seconds; uniform contract V0.4.0C → V0.4.0D, only slot 13's unit changes. No seconds slot is kept. Shaders that drive motion from `vizzie.time` restate their rates per beat (handoff: `OMS_Vizzie_Beta_V0_6_22a_VizzieTimeShaderMod.md`).
- **Piano roll axis in beats** (BLOG0085 · V0.6.21a): The roll's window, zoom, scrub and cue-on-click work in master-grid beats: 16 beats (4 bars) in AUTHORING, 32 (8 bars) in PUBLIC. Lanes sit at their beat on the warp map, so 4 bars stay 4 bars at any TEMPO. The waveform stays a whole-song view.
- **Warp the deck to the master grid** (BLOG0084 · V0.6.20a): Smooth warp. The master clock advances on an even grid at the TEMPO; the track is mapped onto it by its AMU beats, smoothed by a line fit over ±8 beats; the deck's audio is steered every frame (speed = the map's local tempo × TEMPO, plus a pull of at most 2 % that closes a gap over about a second; a gap over 250 ms is jumped).
- **Web Audio deck engine with KEY LOCK** (BLOG0083 · V0.6.17a, 18a, 19a, 19b): The deck plays its decoded track through Web Audio (`makeDeckAudio`) instead of an `<audio>` element, on the audio hardware clock. TEMPO sets the playback rate (BLOG0079, built early in V0.6.18a; that BLOG stays open for PERFORM's tempo source). KEY LOCK runs a WSOLA time-stretch in an AudioWorklet, with onsets found once per track so drum attacks keep their snap.
- **Master music clock as clock of record** (BLOG0082 · V0.6.15a): `CLOCK.beat`, a position in beats on the track's AMU beat grid, is the clock of record; seconds are read and written only through the track's beat map.
- **Master music clock in bars and beats, AMU warp** (BLOG0071 · V0.6.15a to 22a): The story the four tasks above deliver for the single deck: AMU beats act as automatic warp markers onto one master clock in bars and beats. Two-deck sync continues in BLOG0078.
- **Shader authoring template carried by the app** (BLOG0070 · V0.6.08a to 14a): No separate template version line: a copy of the app HTML at any build is the authoring template. The per-shader block (TECHNICAL to the overlay slots) is segmented from the app code; renderer hooks live in `AUTH_GPU`, mode values in `MODES`. Overlay guides are generic: a shader's `OV_PRELUDE` sets `ov_origin` and `ov_m`.
- **Responsive design, host check and surface rendering** (BLOG0069 · V0.6.04a): Two checks pick the surface: the host check (public site or off-site, read once) and the compact viewport (portrait, or 500 px tall or less, re-checked live). Neither detects the device. Names in the code match (`compactMQ`, `isCompact()`, html class `compact`).
- **AMU structure as cue points** (BLOG0068 · V0.6.07a): A click on a block in the piano roll cues to that block's start (beat, bar, section, segment, phrase, key span, pace step). Nothing is saved; the cues come from the AMU data.
- **CREATE: double-tap loaders for parity** (BLOG0067 · V0.6.03a): Double-tap the cover or the waveform for the MP3 picker and the shader for the `.wgsl` picker, as in Pocket Rave. Drag and drop unchanged.
- **AMU piano roll: orientation toggle and interaction** (BLOG0065 · V0.6.05a, 06a, 07a): Vertical or horizontal roll, drag to scrub, zoom with a fixed centre playhead (− / +, pinch, ctrl + wheel), zoom shown as the share of the song in view.
- **Phone authoring layout** (BLOG0063 · V0.6.02f to 02k): Off the public site on a compact viewport, AUTHORING takes Pocket Rave's frame and header with the authoring sections in one column. It can be forced on a wide viewport, where it shows as a 430 px column.
- **Pocket Rave: full-frame default, header cycle, combined music row** (BLOG0062 · V0.6.02a to 02k): Pocket Rave opens full frame; the ONEMANSHYO header toggles full frame and the normal view (off-site a further tap goes to compact authoring); the cover sits beside the waveform; a double tap on the shader in the normal view loads a `.wgsl`.
- **CREATE: Public and Authoring modes in one app** (BLOG0061 · V0.6.01a to 01h, 02l, 02m): Built on ShaderTemplate V11 with the V0.6.0 parts ported in. The public site opens PUBLIC (the V0.6.0 CREATE layout); anywhere else opens AUTHORING (the template layout with the authoring sections). The same elements move between the two arrangements; the VISUAL header switches them off-site. Orientation adds 1:1.

---

## V0.6.0

Packages the V0.5.0 iteration line. Baseline V0.5.04a. Pocket Rave work: song card, double-tap loading, expanded mode.

- **Expanded mode** (BLOG0060 · V0.5.04a): Tap the footer Yobot: the tabs, song card, waveform, version line and footer fold away and the shader fills the frame under the ONEMANSHYO header; the border fades out. Tap anywhere off the shader to come back.
- **Header logo links to onemanshyo.com** (BLOG0059 · V0.5.04a): The link moves from the footer Yobot to the ONEMANSHYO logo in the Pocket Rave header.
- **Double-tap the shader to load a .wgsl** (BLOG0058 · V0.5.03a): A single tap still plays and pauses; a double tap opens the device file picker for a `.wgsl` shader.
- **Double-tap the cover to load an MP3** (BLOG0057 · V0.5.02a): Opens the device file picker; tags, cover, waveform and audio load the same way as a desktop drop.
- **Song card** (BLOG0056 · V0.5.01a): Pocket Rave's song info is a card showing the cover art only. Tap it to flip to the title, artist, label, year and copyright, one line each, no wrapping.

---

## V0.5.0

Packages the V0.4.0 iteration line. Baseline V0.4.02a.

- **LEARN opens the website** (BLOG0055 · V0.4.02a): The LEARN tab, on desktop and on phones, opens the learning page on onemanshyo.com in a new tab. The in-app LEARN panels are gone; the learning content lives on the site only.
- **Waveform scrub** (BLOG0054 · V0.4.01a): Click or drag on the waveform, on desktop or on phones, to move the playhead; the shader follows. Works with or without audio loaded.

---

## V0.4.0

Packages V0.2.x, V0.3.0 and V0.3.1. Baseline V0.3.1. WebGPU/WGSL becomes the only renderer.

- **Beta stripped, alpha promoted** (BLOG0053 · V0.3.1): The original Canvas visual and everything built around it (beta Music panel, session-view timeline, beta waveform, beta Pocket Rave, parameter pills, beta transport, hidden Yo Lab unlock) were deleted. The Yo Lab became the CREATE tab. One shader viewer serves desktop and phone, moving between them as the screen changes; the pop-out mirrors it. Fixed on the way: the phone waveform never drew.
- **Separate alpha/beta deploy channels** (BLOG0050 · closed, superseded by BLOG0053): Not built. Promoting the alpha and deleting the beta removed the problem with one deploy.
- **Invented values stripped, raw AMU passed** (BLOG0052 · V0.3.0): Beat/bar flashes, the invented loudness floor, and pace scaled to the track's own max were removed. Shaders now get raw momentary loudness (LUFS), raw pace, the key at the playhead (mode, tonic, key index), and beat/bar position. Shaders do their own scaling.
- **Fabricated break detection removed** (BLOG0051 · V0.3.0): "Break" was never AMU data; it was a guess from section length that mis-flagged short sections. Removed from the lanes, the visual and the default shader; its contract slots are reserved.
- **Pocket Rave Alpha** (BLOG0049 · V0.2.18a to c): Phones stay in Pocket Rave in both orientations: song info, the visual (tap to play), the waveform, footer. Clean tab switching.
- **Audio drag-and-drop, placeholders, Yobot default cover** (BLOG0046 · V0.2.17a to g): Drop an audio file on the song info box to load it. Placeholders until then, with the Yobot as the default cover.
- **Music info from MP3 tags** (BLOG0045 · V0.2.16a to b): Cover, title, artist, label, year and copyright are read from the file's ID3 tags. Nothing hardcoded.
- **Song info fit + click-to-enlarge cover** (BLOG0044 · V0.2.15a to b)
- **PLAY button casing** (BLOG0043 · V0.2.14a)
- **Piano-roll frame + centred playhead** (BLOG0042 · V0.2.13a)
- **Music-column layout + messaging cleanup** (BLOG0041 · V0.2.12a to d): Even three-way split, button sizing, all status moved to the bottom message bar.
- **Drag a WGSL file onto the visual** (BLOG0040 · V0.2.11a): Drop a `.wgsl` file on the viewer to load it.
- **Label pass + smart Apply** (BLOG0039 · V0.2.10a to c): MUSIC tab renamed CREATE; "Music Understanding Controls". Apply compiles a full shader as-is and wraps a fragment-only paste.
- **Record to video with audio** (BLOG0038 · V0.2.09a): Records the visual with the track's audio; MP4 where supported, WebM otherwise.
- **Viewer moved in-page** (BLOG0037 · V0.2.08a): The shader viewer no longer runs in an iframe. Direct uniform writes and hot-swap compiles; the reason it runs like a game engine.
- **Orientation toggle 16:9 / 9:16** (BLOG0036 · V0.2.07a to b)
- **SOLO moved to the controls header** (BLOG0035 · V0.2.06a)
- **Transport moved into the music column** (BLOG0034 · V0.2.05a)
- **Per-bus control modules** (BLOG0033 · V0.2.04a to b): Six bordered bus modules; each lane a cell with its chip above its encoder.
- **Rotary encoders** (BLOG0032 · V0.2.03a to g): Encoders under the AMU section: drag sets intensity, press solos, double-click resets.
- **About/Learn copy + Pocket Rave single source** (BLOG0031 · V0.2.01a to i): New About copy; Pocket Rave's About and Learn copy the desktop panels instead of duplicating them.
- **Alpha → Beta layout prep** (BLOG0030 · V0.2.02a to h): Info row above the controls: song info and waveform on the left, a true 16:9 viewer on the right.

---

## V0.2.0

Packages the V0.1.x line. Baseline V0.1.05v.

- **WebGPU/WGSL alpha** (BLOG0029 · V0.1.05a to v): A WebGPU version of the visual driven by an AMU-native uniform contract, with its own layout, a vertical scrolling piano roll, per-parameter knobs, and a live code editor with hot-swap compile. Needs HTTPS.
- **The Yo Lab: hidden R&D tab** (BLOG0028 · V0.1.04a to b, 04f): An experiment surface in the same file, reached from LEARN, off the public tab row.
- **Pocket Rave: portrait phone view** (BLOG0027 · V0.1.03a to c): A branded portrait-only view with tap-to-play that replaces the desktop app on phones.
- **Performance tuning** (BLOG0026 · V0.1.02a to b): Cached waveform and throttled timeline redraws ended the mouse/keyboard stall; the clock no longer sputters when the tab regains focus.
- **Example audio loads itself on the site** (BLOG0025 · V0.1.01a to b): The hosted page fetches the example track, so the waveform and audio are there with no upload.

---

## V0.1.0: first published release

Packages the V0.0.x development line, published to vizzie.onemanshyo.com.

- **LEARN simplified to a website pointer** (BLOG0024 · V0.0.21a to b)
- **Pop-out corner icon** (BLOG0023 · V0.0.20a): A small expand icon in the visual's top-right corner replaces the text button.
- **Colour system** (BLOG0022 · V0.0.19a to d): Rainbow bus headers (RHYTHM red, STRUCTURE orange, KEY yellow, PACE green, LOUDNESS blue, INSTRUMENTS violet); 12 pairwise-distinct lane colours plus white for beat; every parameter got its own colour-matched element in the visual.
- **End-of-track reset + loop** (BLOG0021 · V0.0.17a, 18a): At the end the playhead returns to zero and the transport resets; LOOP keeps it going from the start.
- **User-facing AMU→visual mapping** (BLOG0020 · closed, no build): Covered by the per-lane controls in the app plus the mapping table in the shader authoring template.
- **WGSL renderer path** (BLOG0019 · closed, no build): Realised through the Yo Lab alpha (BLOG0029), later the whole app (BLOG0053).
- **AMU parameter pills** (BLOG0017 · V0.0.4a to b): An early readout row; removed when the design system and timeline labels replaced it.
- **Controls above the waveform** (BLOG0016 · V0.0.15b)
- **Pop-out window at native resolution** (BLOG0015 · V0.0.15a, 16a): The visual in its own window, rendered at that window's resolution; double-click for fullscreen.
- **Solo any parameter** (BLOG0014 · V0.0.12a, 13d, 13f, 13g): Click a chip to solo a lane, a group header to solo a bus; solos stack; a master SOLO clears all. Soloed elements keep colour, the rest go grey but keep moving. Rebuilt onto one solo module after the first version's two id systems drifted apart.
- **Full-canvas visual + distinct palette** (BLOG0013 · V0.0.13a to c, 13e): A wheel that fills the frame width, one colour-matched layer per AMU parameter.
- **Session-view vertical timeline** (BLOG0012 · V0.0.11a): Parameters as columns, time running top to bottom, vertical scrub snapping to the bar.
- **Waveform view** (BLOG0011 · V0.0.10a to c): The real waveform from the uploaded audio, bar-aligned, playhead in sync; a placeholder before audio.
- **Transport controls** (BLOG0010 · V0.0.9h): Play/pause; spacebar toggles.
- **Tabs & chrome** (BLOG0009 · V0.0.9i to k, 14a to b): MUSIC / ABOUT / LEARN tabs, section relabels, unified header colours, inline status removed.
- **OMS message system** (BLOG0008 · V0.0.9e): Hover hints, action messages and errors in one bar at the bottom.
- **Full V2 AMU data on every lane** (BLOG0007 · V0.0.9c to d): Sections, segments, phrases, key, pace, loudness and per-instrument activity all drawn from the sidecar.
- **INFO section + song box** (BLOG0006 · V0.0.9a to b, 9f to g): Song box with cover and credits, and the visual in its own box.
- **OMS design system + header/logo** (BLOG0005 · V0.0.6a, 7a to b): Rebuilt inside the shared OMS design system with the Yobot logo and favicon.
- **AMU timeline** (BLOG0004 · V0.0.5a to c, 8a to c): From a single structure strip to a lane per parameter with bus groups and drag-to-scrub.
- **Every AMU field drives an element** (BLOG0003 · V0.0.3a)
- **Audio upload: the clock rides the real track** (BLOG0002 · V0.0.2a)
- **AMU-driven visual core** (BLOG0001 · V0.0.1a): One self-contained HTML file; the clock rides the musical timeline.

---

**END OF CHANGELOG**

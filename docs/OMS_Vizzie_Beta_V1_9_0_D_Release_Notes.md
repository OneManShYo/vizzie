# OMS Vizzie app [Beta V1.9.0] Release Notes

**Run date:** 2026-12-12  
**Current Unix Epoch:** 1797067908  
**Document purpose:** User enhancements since V0.2.18c, newest first.  
**Filename:** OMS_Vizzie_Beta_V1_9_0_D_Release_Notes.md  

## About this document

Vizzie Beta V1.9.0. License: GPL-3.0 (software); embedded assets, see the ABOUT menu.

---

## V1.9.0

- **Pocket Rave is PLAY in modules.** On a phone, VISUAL, MUSIC, LIBRARY and MUSIC UNDERSTANDING each sit in their own box, with GLOBAL on top. Tap a section's icon to fold it away and tap again to bring it back.
- **Every panel fits.** SELECTA, EQ, FX and settings open where the LIBRARY is, on a phone and on a computer, with the same small knobs and one readout. Hold a panel's button to reset it.
- **Pinch works like the header tap.** Pinch out to fill the frame with the picture, pinch in to come back. The ONEMANSHYO header always stays.
- **The full app keeps its shape.** PLAY on a computer is now five clear sections: GLOBAL, MUSIC, VISUALS, LIBRARY and MUSIC UNDERSTANDING. A short, wide window keeps the full app.
- **MUSIC and VISUALS are filters.** In any list (the LIBRARY, a set, the QUEUE), tap MUSIC or VISUALS to show only that; tap again for everything. X clears the list. SETS opens and closes your sets.
- **Pick and remove faster.** Shift+arrow extends a selection and Cmd-A picks every row. Remove music only, or music with its paired visual, from the row menu.
- **Drag on touch.** Press and hold a row to move it or drop it into the QUEUE.
- **CLEAR starts fresh,** with the default visual back on the stage.
- **SHOUT OUT credits scroll together,** right to left, and pause before they come round again.
- **Zoom to any %.** Double-click the piano roll's zoom and type the % you want.
- **Two ways to start authoring:** DEFAULT STAGE for a scene and DEFAULT CUBE for an asset.
- PLAY and PAUSE answer a click anywhere on the button. Panels and folds glide.

---

## V1.8.0

- **The QUEUE.** Drag songs and visuals onto QUEUE to build a list as you go. A song brings its paired visual, and a whole set drops in at once. It plays, mixes, records and saves like any set.
- **The LIBRARY works the way you expect.** Drag rows to put them in your own order, in any view. Shift-click or Cmd-click to pick several and drag them together. Swipe left on a row to delete it, or right-click (press and hold on touch) for its menu: Load, Add to QUEUE, Remove. SETS sorts by name or track count.
- **Add folder.** Pick a whole folder, subfolders and all, beside add files (on a computer).
- **Save what you see.** The save button writes exactly the songs on screen, in that order, with their pairs and mix settings. Files are named by the set's name, the date and a time stamp, so nothing is ever overwritten.
- **AUTO MIX is on from the start.** MIX PT now counts back from the song's end by section, segment or phrase; MIX DUR is the whole mix. The numbers sit beside the knobs, and the mix zone shows as a soft tint on the waveform.
- **Sets carry their knobs.** A set sets the SELECTA knobs for each mix, and saving writes them back.
- **Full screen by pinch.** Pinch out on the picture to fill the screen, any shape, no bands; pinch in or tap to come back.
- **Pocket Rave is PLAY.** On a phone or a small window you get PLAY's own controls: the transport, the full LIBRARY and all twelve Music Understanding lanes. MUSIC UNDERSTANDING can expand up over the LIBRARY.
- **The full app when it fits.** The page switches to Pocket Rave only when the window is too small for it, and never shows a black picture.
- **Rename and the banner.** Double-click or press and hold the artist name or the tagline to change it. The new banner button turns the tagline on and off, and it now flies left to right.
- **The piano roll's playhead** travels across the whole song by default; the playhead button switches to the fixed middle.
- **Song and session counters.** GLOBAL shows the session's position and time; the song's sit after LOOP.
- **REC records the whole mix,** every song after a handover included, keeps long takes safe in the browser and names each file with the build and a time stamp.
- **Everything plays once and stops,** unless LOOP is on. A song loaded with nothing playing plays at its own tempo.
- **Download a whole pack** from the website: songs, analyses, covers and visuals in one zip that drops straight back in.
- **Chippy is the demo.** With nothing loaded, Vizzie plays Chippy's tune, and every lane follows it.
- A new no-art cover: the Yobot Squint on Barbie Pink.
- The safety limiter now keeps peaks under 0 dB between samples too.

---

## V1.7.0

- **Record your own mix.** With AUTO MIX on, the SELECTA panel records every mix and every knob or tempo change. Stop, and it is saved as a set and added to SETS.
- **Sets play back their mixes.** A recorded set mixes each song in exactly as it was recorded, visuals and tempo included. A set made from an Ableton mix can carry its start points and its volume and bass moves.
- **Six SELECTA knobs:** MIX PT (where the mix sits, up to 10 segments before the last section), MIX DUR (instant to 32 bars), TEMPO DUR (instant to 16 bars), VIS MODE, and two new ones: **VIS FREQ** (when the visual changes: at each mix, two, four or eight times a song, or chaos) and **VIS DUR** (how long the visual blend takes).
- **LIBRARY:** a double-click on a set shows its songs without stopping the music; an imported set opens by itself; a dropped set loads its first song when nothing is playing.
- **One set file format** (OMS set schema version 2) for every OMS tool. Older set files no longer load.
- **No more clipping.** A safety limiter keeps the output under -1 dB on every screen, whatever the songs and the mix.
- **Links for everything.** Beside a set's link, a song (`?song=`) or a shader (`?shader=`) now has its own link and page, from the content published with Beam Me Up.
- **CREATE: CHIPPY.** A chiptune made from the loaded song's Music Understanding plays along while you author: same tempo, key and sections. The dice rolls a new tune over the same song.
- The example song streams wherever Vizzie runs, with a backup source.
- Pocket Rave's two views have names: the **Canvas view** and the **Controls view**.

---

## V1.6.0

- **AUTO MIX and SELECTA, version 2.** AUTO MIX runs the mix; the SELECTA decides how it sounds and looks, from a list of numbered settings: where the mix sits and how long it is, how the volumes and bass move, how the visuals blend, and what the tempo does. SELECTA ID 1 (house club) is the one built in.
- **The visuals mix too.** During an AUTO MIX the next song's paired visual comes up as the music does and takes over at the end, blended in the SELECTA's mode.
- **SELECTA knobs.** The SELECTA button opens four knobs: **POINT** (mix at the last section, or one or two sections earlier), **LENGTH** (4 to 32 bars), **TEMPO** (how long the tempo takes to reach the new song after the mix) and **MODE** (how the visuals blend). Turn them for a hot radio-style mix or a long house blend; they apply from the next mix.
- Every mix happens: the old 'no beat mix past 5 %' refusal is gone. After the mix the tempo moves to the new song's own.
- PLAY's **MUSIC header** holds what plays next: PLAY NEXT · CONTINUOUS · SHUFFLE · AUTO MIX · SELECTA. Under the waveform: PLAY · CUE · LOOP, then EQ · FX · Settings.
- PLAY's **VISUALS header** gets **FOLLOW** and its own PLAY NEXT, CONTINUOUS and SHUFFLE: the visuals follow the song pairs, or run their own list.
- **LIBRARY:** expand the list down over Music Understanding for more rows; **add files** from a picker (iPad); Music Visual Pair sits beside save.
- **Settings** on PLAY: eight across, the full width.
- EQ, FX, Settings and SELECTA drawers all look alike: each column in its own outlined box.
- The PLAY layout fits any window shape: no gap under the picture; Music Understanding fills the rest.
- **Touch:** drag a knob with a finger and it turns; the page no longer scrolls.
- The piano roll orientation button moves to the Music Understanding header, as a little cascade of bars.

---

## V1.5.0

- The tabs have new names: **PLAY** (music with visuals, the old CREATE), **CREATE** (authoring shaders, the old AUTHORING) and **PERFORM**.
- **AUTO MIX** on PLAY: turn on the blender and each song mixes into the next at the end of its last full section, beat to beat, like a house DJ: the next song comes up with its bass out, the bass swaps, the first song goes out. The tempo holds during the mix and moves to the new song's afterwards. The mix is shaded on the waveform, with curves for each song.
- **SELECTA** (the record button) picks AUTO MIX's style. SELECTA 1, house club, is the first; more to come.
- PLAY: **EQ** and **Settings** sit beside FX at the right end of the controls row. The EQ plays on PLAY and the RGB colours the picture.
- PLAY: **double-click a set** and it plays through from its first song, each song with its visual.
- **Set links**: each Yodega pack has its own address on the website, opening the set ready to play; bookmarks and shared links show its name.
- Pocket Rave: PLAY NEXT, CONTINUOUS, SHUFFLE, EQ, FX and Settings on the MUSIC header; orientation and REC on the VISUAL header. The EQ and effects now play on Pocket Rave.
- Drop a **zip** of a set or a pack and it comes in as if you had dropped its files.
- A song with no artwork shows the Yobot placeholder instead of the previous song's art.
- Something playing? A drop goes into the LIBRARY only, on every tab, and nothing on the deck changes.
- PERFORM: the panel strip is **ISO · EQ · FX · MODE · Settings**; both decks' Settings open from its gear. The ISO drawer has big knobs with the bands drawn behind them.
- PERFORM: the lock on each deck decides whether a playing deck takes a new song (locked: refused; unlocked: it stops and loads). Shaders load any time.
- PERFORM: switching a visual effect keeps its amount and comes in on the next QUANT step.
- PERFORM: a Shaka on the MIXER header takes the credits off OUT for the audience; the decks keep theirs.
- PERFORM: only Midi Fighter Twisters are listened to; other MIDI devices are ignored.
- A pop-out in full screen no longer freezes the picture.
- LIBRARY: no blue outline when you click in the list; save and X are evenly spaced.
- The website's demo album has gone for now; the YoPacks are the sets, and the reference song is the default.

---

## V1.4.0

- Music Visual Pairs: the new button in each deck's controls row pairs the song with the shader on that deck. Load a paired song from the LIBRARY onto any deck and its shader comes with it.
- OMS sets: the save button in the LIBRARY header writes your set and its pairs to one `.omsset` file. Drop it back in and the set and its pairs return.
- Drop a folder of tracks and it becomes a set, named after the folder, tracks A to Z.
- Sets sort: with a set applied, click TITLE, ARTIST, BPM or KEY; the cyan dot puts the playlist order back.
- Yodega: the artist's own sets of music and visuals, paired and ready to play, now appear in the LIBRARY on the website, beside the demo set.
- SHOUT OUT is on when you open the app, solid white over a soft shade so it reads over any picture, and fades in and out on the beat.
- SHOUT OUT: on the mixer and in its pop-out, the credits scroll by, Deck A then Deck B. In square and vertical pictures a long line scrolls under its label instead of being cut.
- The tagline scrolls across the top of the picture. Double-click the tagline in the header to turn it on or off; it starts off.
- REC records at the full export size (1920 × 1080, 1080 × 1080 or 1080 × 1920), with SHOUT OUT and the tagline in the file when SHOUT OUT is on.
- Chip ranges: click a section, segment or phrase chip, then Shift+click another, to pick or loop everything between. On CREATE the range stays until Esc, and REC renders it.
- The pop-out is sharp at any window size.
- PERFORM: Pop Out at the right end of the MIXER header opens the mix in its own window.
- PERFORM: the ISOLATOR has its own drawer, opened by ISOLATOR left of EQ.
- The visual level is called VISUAL and the music level MUSIC, everywhere.
- TEMPO follows the song you play, tempo changes included, until you set it yourself; double-click TEMPO to follow again.
- KEY LOCK is gone from the decks: it did not work well enough in the browser.
- CREATE: CONTINUOUS PLAY is on when you open the app. The FX button has a dot while an effect is on; Shift+click resets them all.
- CREATE: in a smaller window the Music Understanding lanes keep their size and the LIBRARY shows more rows.
- Fixed: a track loaded from the LIBRARY sometimes kept the previous track's grid and tempo.
- The default scene's Yobot sits a little lower and lets the shader show through.
- AUTHORING opens on BoxBot Squint walking in front of an orange floor, with the grid on and the piano roll showing the whole song.
- AUTHORING: the scroll lock keeps the picture in place while you scroll through the music below it. Object tiles are half the size.
- Shaders can read the song's whole structure (which sections are busiest, what comes next), and every animation in the template moves on the music.

---

## V1.3.0

- SHOUT OUT: the Shaka button in the GLOBAL bar puts the song and the visual's credits bottom left of the picture, on CREATE, AUTHORING, each PERFORM deck and OUT, for as long as it is on.
- PERFORM: two small level meters between the AUD knobs show each deck is sending sound.
- PERFORM: a lock icon next to each deck's name. Locked, no track can be loaded onto that deck while it plays.
- PERFORM and CREATE: loading a track onto a playing deck stops it and loads the new track stopped at the start, ready to play.
- LINK: turning LINK on glides VID to AUD over one beat, on QUANT. AUD never moves, so the volume never jumps.
- KEY LOCK is off when you open the app.
- Midi Fighter Twisters, remapped and finished: Library on the top outer knob (turn = the list, push = load stopped, double push = load and play on QUANT, push and turn = master tempo, hold = tempo reset), WF Cue next to the gains (push and turn = section, segment or phrase), Video Gain double push = LINK on, Settings and AMU on the bottom row, Settings double push resets a setting. EQ and FX open with a push, without a kill. The side buttons do nothing; a Twister that slips to another bank comes straight back.
- Twisters: knobs no longer jump on fast turns or when both units report the same name.
- The website no longer asks for MIDI access.
- AUTHORING opens on Yobot Squint, an asset built to the new asset standard: front view, ORBIT, TILT, LENS and SPIN, grey background, a grid in metres with the ground line, REF (a 1.8 m person) for size.

---

## V1.2.0

- PERFORM plays from two Midi Fighter Twisters, one per deck, straight out of the box (no setup tool; Chrome). Press a knob on the left Twister for Deck A, then the right one for Deck B. Gains, EQ, RGB and FX turn and kill as on screen, and turning an EQ or FX knob opens its drawer. The rings show the app's values and the knobs carry on from them.
- Twisters: a Library knob on each scrolls the LIBRARY and loads onto its deck; WF Cue picks a section of the song and jumps there on QUANT, and stays on it as a cue point; AMU Solo solos the groups and lanes, and a double push clears them.
- KEY LOCK decks stay in time with the grid: no more slow drift.
- KEY LOCK sounds clean: the echo and the muddy kicks are gone.
- Loading a track onto a deck with its volume down no longer thumps.
- A cued block in the piano roll fills orange while it waits for QUANT.
- PERFORM: the EQ and FX buttons have dots, one per drawer column, that glow while something in that column is off its default. Shift+click a button to reset: left third Deck A, middle both, right third Deck B.
- Settings: the button's dot glows while a setting is off the shader's default, and Shift+click puts them all back. In the drawer, W A S D and the arrows move between the knobs and Shift+arrows change them.
- The header name and the tagline: tap the power light and type up to 75 characters in either; the tagline now reads "Music makes magic!".

---

## V1.1.0

- CREATE and PERFORM are separate now. CREATE has its own deck (AUTHORING and Pocket Rave use it too); PERFORM has its own Deck A and Deck B. Loading, playing or changing a shader on one never touches the other. Switch tabs and the one you leave pauses. The tempo is shared.
- CUE, right of PLAY / PAUSE on CREATE and on each PERFORM deck: back to the start of the track. While playing it lands on the next QUANT step and keeps playing.
- Drop files anywhere in the app, on any tab: they go into the LIBRARY. With nothing playing on CREATE, the deck also loads the first song and shader of the drop, in LIBRARY order. While a song plays, or on PERFORM, nothing on a deck changes.
- LIBRARY: ALL · MUSIC · VISUALS · SETS, and X at the far right to clear it. A dropped .m3u8 playlist becomes a set: SETS lists them, double-click or Enter applies one (its tracks, in its order) and again turns it off.
- LIBRARY: tracks show their MP3 title and artist, the same everywhere. Columns TITLE, ARTIST, BPM, KEY (VISUALS: TITLE, AUTHOR, VER, TYPE). Click a heading to sort; click again to reverse.
- Load a song onto a deck that is playing and it switches on the next QUANT step, from the new song's bar 1, with no gap. PLAY cancels a waiting switch.
- A shader loaded while music plays swaps on the next QUANT step, as songs do.
- PERFORM: ISOLATOR (LOW · MID · HIGH, full kill) in the MIXER header; MASTER volume and DSP (compressor / limiter presets, from Dojo) at the right end of the global strip.
- PERFORM: a TRIM knob tops each EQ column: input gain for the sound, overall gain for the picture.
- PERFORM: LINK, the chain between each deck's VID and AUD, is on: move AUD and VID catches up, then follows. Move VID and it unlinks.
- PERFORM: VID starts at 0, so OUT is black on open. Double-click VID goes back to 0.
- PERFORM: MASTER follows the music. The deck started first is master; it hands over when it stops or its AUD goes to 0, and with nothing playing the deck that is up in the mix takes it. Click a deck's MASTER to pick it yourself. Loading a track never changes a playing deck's tempo.
- PERFORM: each deck's waveform shows the track that is on it (it kept the first track's).
- Keyboard everywhere: W A S D, Tab and the arrows move the same way over every control, the tabs and AMU lanes included. Enter turns things on and off. Shift+arrows change a value. PERFORM: Shift+A, Shift+B, Shift+M jump into Deck A, Deck B, the mixer. Shift+L jumps into the LIBRARY on CREATE and PERFORM. In the LIBRARY list A / ← loads Deck A and D / → Deck B; on CREATE Enter loads. In an open EQ, FX or MODE drawer the keys stay in the drawer.
- Pocket Rave: tap the header in full frame for the normal view: the 16:9 visual, the music row, and Music Understanding's structure and instrument lanes. Tap the visual to play or pause; pinch the roll to zoom.
- AUTHORING on a small screen: the stage keeps its 16:9 height in every orientation, so nothing jumps.
- For shader authors: name a shader in its .wgsl with `// @title`, `// @author`, `// @type` and `// @desc` under the first line; the LIBRARY and the messages use them. New shaders from the template start with these lines.

---

## V1.0.0

- Shader settings: when a shader has its own settings, a Settings button shows on its stage (AUTHORING, CREATE, each PERFORM deck). It opens a rack of 32 slots, 4 rows of 8. Turn a knob or type a value and the picture follows at once. Double-click goes back to the default.
- On CREATE the Settings rack slides out sideways over MUSIC, so Music Understanding stays in view.
- Each PERFORM deck has `</> Code` in its header: its shader's code over its stage, with Apply, Copy and Export.
- Export, in every Code view, downloads the shader to Downloads as its next version (`_V12` after `_V11`) with your current settings as its defaults, so it opens with the look you tuned.
- PERFORM: EQ. The EQ drawer has HIGH, MID and LOW for each deck's sound (−26 dB to +6 dB) and RED, GREEN and BLUE for each deck's picture.
- PERFORM: the strip under the MIXER reads EQ · FX · MODE. The EQ and FX drawers show deck A's columns on the left and deck B's on the right, visual outside, audio inside, as the mixer.
- PERFORM: video mix modes. MODE has sixteen ways to combine the decks in OUT: MIX, NAM, ADD, SCRN, MULT, OVER, DIFF, LUMA, DARK, SOFT, EXCL, INVL, SUB, DODGE, BURN, COLOR. The message bar gives each mode's full name. To cut, pull a VID to 0.
- One rule for every knob in the EQ and FX drawers, on CREATE's FX panel and on the mixer: click to select, Enter to kill or restore, double-click to go back to the default. A killed knob dims and keeps its level. Tab moves to the next knob.
- PERFORM: the mixer's four knobs have no labels; the message bar shows the level. AUD works in dB, spread evenly by ear.
- PERFORM keyboard: M goes into the mixer. W A S D move around the MIXER column: the knobs, the EQ · FX · MODE strip and the open drawer. Enter on the strip opens a drawer, Tab goes into it, Escape comes back out to its button.
- PERFORM: the MIXER and LIBRARY column is wider and PERFORM sits closer to the frame.
- Selected and active controls show their colour: purple for visuals, cyan for audio.
- AUTHORING: the Music Understanding lanes are chips, as on CREATE and PERFORM. The cover and waveform are slim, as on CREATE, and the piano roll opens horizontal.
- The metal inserts on the wood panels run all the way to the top.
- For shader authors: uniform contract V0.5.0A. Declare a shader's settings in the `.wgsl` with `// @setting` lines and read them from `settings[N]`. Shaders written for V0.4.0D run unchanged.
- For shader authors: the template's fourteen standard settings, SCALE, ROTATION, OFFSET_X, OFFSET_Y, PIVOT_X, PIVOT_Y, TILE, TIME_OFFSET, SPEED, REACT, HUE, SATURATION, VALUE and CONTRAST, fill the first two rows of the rack. A shader's own settings start on row 3.
- The blueprints now come with the app as F: an HTML file you can open and edit, and a PDF printed from it.

---

## V0.11.0

- CREATE is now music and visuals: MUSIC on the left (cover, waveform, controls, LIBRARY), VISUALS on the right, and Music Understanding across the bottom, filling the window.
- The LIBRARY is always open on CREATE. On the website it lists the demo playlists (BIG WHEEL ENERGY); a playlist shows its tracks in its own order, title first. Double-click or double-tap a track to load and play it. Drop your own files on the LIBRARY to add them.
- FX on CREATE: two music effects and two visual effects for the deck. The visual effects show on the stage, in Pop Out and in REC.
- Double-click an FX knob to reset it to its default, on CREATE and PERFORM.
- PLAY NEXT, CONTINUOUS PLAY and SHUFFLE on CREATE. SHUFFLE puts the list in a random order and plays it in that order.
- SOLO and the piano roll zoom sit at the right of the Music Understanding header.
- Off the website, AUTHORING has its own tab, after PERFORM, for building shaders.
- A HELP tab with LET'S DO THIS: eight things to try.
- iPhone and iPad: the music plays when you tap PLAY, silent switch on or off. The website opens faster: songs and their analysis are fetched when you play them.
- The strip with the red power light and the jacks now frames the whole app. Tap the power light to put your own name in the header for the session.
- New colours: Purple People Eater, Barbie Pink, Green Slime, Yellow Man, Orange Julius, Goblin White and Red Hots. Each Music Understanding lane shows in its group's colour.

---

## V0.10.0

- QUANT is on CREATE's global strip too, next to TEMPO: one value shared with PERFORM.
- Cues wait for QUANT whenever the track is playing: a click on a piano roll block or on the waveform lands on the next step. With QUANT at None it jumps at once.
- Click the waveform to cue; drag it to scrub.
- LOOP is back, right after PLAY, on CREATE and on every PERFORM deck. On, the whole track loops. Click a piano roll block and that block loops instead; click it again to go back to the whole track.
- REC records from the playhead. Click a block while stopped, then REC: it records exactly that block and stops. With LOOP on, the block loops and the recording runs until you press REC again.
- The block that is looping or picked lights up on the piano roll.
- The song info line scrolls on every deck, in both CREATE modes, and stays until you click the cover again.
- CREATE on the website: a slim music row, the controls row, and the Music Understanding lanes as chips with their own piano roll, all beside the visual without scrolling.
- Drop files or whole folders on a deck: it takes the first MP3, Music Understanding `.json`, `.wgsl` and square cover image, and tells you what it ignored. Every drop zone shows the same simple "Drop files" hint.
- Drop a square cover image on a deck to use it as the track's cover.
- PERFORM: a master PLAY in the global strip pauses the whole mix and starts it again from the same spot. Spacebar does the same.
- PERFORM: each deck's Music Understanding lanes are chips: click to solo.
- PERFORM: the LIBRARY. Drop your gig folder on the MIXER column: every MP3 with its Music Understanding `.json`, every shader at its latest version, covers that share a track's name. Filter by ALL, MUSIC or SHADERS. Click an entry, then ← for Deck A or → for Deck B, ↑ / ↓ to move, Delete to remove; or drag it onto a deck.
- PERFORM: playlist QUEUE. Drop an `.m3u8` exported from your music player (Swinsian, for example) with the music, in either order, and QUEUE shows the library in the playlist's order.
- PERFORM: MODE · FX · EQ under the MIXER. MODE and FX slide a panel down over the LIBRARY.
- PERFORM: FX. Each deck has two music effects (Filter, Washout, Dubby, Delay, Reverb, Flanger, Phaser, Bitcrush) and two visual effects (RGB Split, Feedback, Glitch, Pixelate, Scanlines, Mirror, Kaleidoscope, VHS, Shake, Tone, Tile, Rotate, Zoom). Drag a knob for the amount; click it to kill or restore on QUANT; click the box under it and use the arrows to change the effect.
- New tagline: Music drives the vision ;)
- The Yobot icon is gone from the header and Pocket Rave.
- The user guide lists every message the bar shows and every keyboard shortcut.
- The V0.9.0 known issue with hover help came from a Chrome extension, not Vizzie. If hover help stops after a click in Chrome, check your browser extensions.

---

## V0.9.0

- A PERFORM tab, when the app is opened off the website: DECK A, the MIXER and DECK B side by side, fitted to the window. Deck A is the same deck as CREATE's; deck B is a second deck with its own track, shader, waveform, lanes and piano roll.
- PERFORM's global strip across the top: TEMPO, QUANT and the master position.
- QUANT: PLAY and cues wait for the next step of the master grid when another deck is playing. Steps: None, 1/4, 1/2, 1 Bar, 2 Bars, 4 Bars, 8 Bars. PLAY blinks while it waits; press again to cancel.
- The tempo follows the playing deck that started first; its MASTER indicator is lit. When it stops, another playing deck takes over. The tempo never jumps on a start, a stop or a handover.
- Master position: the session in bars.beats.sixteenths, counting from the first PLAY and holding while every deck is stopped. Double-click to go back to 1.1.1.
- OUT shows both decks blended at their VID levels (MIX). Four encoders: A VID, A AUD, B AUD, B VID. VID sets a deck's strength in OUT, AUD its volume. VID opens at the middle, AUD at zero.
- Each PERFORM deck: KEY LOCK and MASTER in its header; PLAY, the roll zoom, the roll orientation, the deck position and SOLO under the waveform; the cover and waveform in a slim row; the Music Understanding knobs without labels, the coloured knob is the lane, solo shows on the knob.
- PERFORM deck rolls open at 25 % zoom, horizontal.
- An MP3's own cover art shows on the PERFORM deck.
- Drop an MP3, its Music Understanding `.json` or a `.wgsl` anywhere on a deck, one to three files at once. While you drag, the deck shows where the drop goes and what it takes.
- TEMPO is one field in the global strip at the top of CREATE and PERFORM. Click it, then ↑ / ↓ for whole BPM, ← / → for hundredths, or type a value and press Enter. Double-click goes back to the master deck's own tempo.
- KEY LOCK is on when a deck opens.
- Every deck opens paused.
- The song info is one line: title · artist · BPM · key. If it is too long for its box it scrolls. The waveform still works under it: drag to seek, double-tap to load.
- The piano roll zoom is a field: click it, then ↑ / ↓ through 0, 25, 50, 75 and 100 (0 = closest, 100 = the whole song). Pinch and ctrl + wheel still zoom freely.
- PLAY / PAUSE keeps one width, so nothing beside it moves.
- CREATE: the global strip holds TEMPO and the position (bars.beats.sixteenths).
- CREATE: one controls row: PLAY, KEY LOCK, the roll zoom, the roll orientation and, at the far right, SOLO. LOOP is gone.
- CREATE: REC on a paused track records the whole track, start to end. On a playing track it records from where it is.
- CREATE on the website: the controls row sits under the music, and the cover and waveform are larger. The song info there stays the full panel (title, artist, label, year, copyright).
- The default Yobot Squint is sized as in the Halloween Bounce video.
- Known issue: hover help in the message bar can stop appearing in Chrome after switching to PERFORM. Clicking a control still shows its help.
- Known issue: on PERFORM, SOLO lights cyan; on CREATE it lights pink.

---

## V0.8.0

- KEY LOCK is now its own button beside LOOP, as on DJ hardware. The transport reads PLAY · LOOP · KEY LOCK · TEMPO.
- Load a track's Music Understanding file: drop its Sozo `.json` on the music row (or double-click the cover or waveform and pick it). The roll, readout, cue points and visuals switch to that track, and TEMPO goes to its BPM. Load its MP3 the same way, before or after; if the two lengths don't match, the message bar tells you.
- The readout shows the track's real key.
- For shader authors: the grid follows the shader's camera, in metres, stepping from 1 m / 10 cm down to 1 cm / 1 mm as the camera gets closer.
- For shader authors: everything is written in music time, bar.beat (62.1 = bar 62, beat 1).
- For shader authors: a shader file can pack its own song (MP3, cover, Music Understanding data), so it opens complete and can be shared as one file.

---

## V0.7.0

- CREATE has two modes in one app. On the website it opens in PUBLIC. Opened anywhere else, it opens in AUTHORING, the shader authoring workspace that used to be a separate template. Click the VISUAL header to switch.
- TEMPO: set the tempo with − and +, or type a value. The audio, the visual and the piano roll all follow. The % shows the change from the track's own tempo; double-click the value to reset it. The range is half to one and a half times the track's tempo.
- KEY LOCK: keeps the pitch when you change the tempo, and keeps drum hits sharp. Off, the pitch moves with the tempo like a turntable.
- The music clock counts bars and beats. Visuals and audio stay locked to the beat at any tempo.
- Piano roll: switch it between vertical and horizontal. Zoom with − and + or pinch; the % shows how much of the song is in view. Drag it to scrub. Click a block to jump to its start; Music Understanding gives you cue points for beats, bars, sections, segments, phrases, key and pace. The window counts beats: 4 bars in AUTHORING, 8 bars in PUBLIC.
- Double-click the cover or the waveform to load an MP3, or the shader to load a `.wgsl`, on desktop as well as on phones. Drag and drop still works.
- The cover flips to the song info in every mode.
- Orientation now cycles 16:9, 1:1 and 9:16.
- Pocket Rave opens with the shader filling the frame. Tap the ONEMANSHYO header to switch between full frame and the normal view; a double tap on the shader in full frame does the same. In the normal view the cover sits beside the waveform.
- The default visual is the Music Understanding test tunnel, with Yobot Squint on top.
- For shader authors: `vizzie.time` now counts beats instead of seconds (uniform contract V0.4.0D). Shaders that move with `vizzie.time` need their speeds restated per beat.

---

## V0.6.0

- Pocket Rave: the song info is now a card showing the cover art. Tap it to flip to the song info; double-tap it to load an MP3 from your device.
- Pocket Rave: double-tap the shader to load a `.wgsl` file from your device. A single tap still plays and pauses.
- Pocket Rave: tap the Yobot at the bottom to fill the frame with the shader. Tap anywhere off the shader to come back.
- Pocket Rave: the ONEMANSHYO logo at the top opens onemanshyo.com.

---

## V0.5.0

- Click or drag on the waveform, on desktop or phone, to move the playhead. The shader follows. Works with or without audio loaded.
- The LEARN tab opens the learning page on onemanshyo.com in a new tab.

---

## V0.4.0

- WebGPU/WGSL is the only renderer. The original Canvas visual is removed.
- The former hidden Yo Lab is now the CREATE tab. The CREATE tab, the phone view and the pop-out all show the same shader.
- Load a shader by dropping a `.wgsl` file on the visual, or paste code into the editor and click Apply.
- Twelve Music Understanding lanes (beat, bar, section, segment, phrase, key, pace, loudness, drum, bass, vocal, other), each with an encoder: drag to set intensity, press to solo, double-click to reset. Click a bus header to solo the group.
- Scrolling piano roll of the music data under the controls.
- Drop an MP3 on the song info box to load it. Cover, title, artist, label, year and copyright are read from the file's tags.
- Record the visual with the track's audio to a video file (MP4 where supported, otherwise WebM).
- Switch the viewer between 16:9 and 9:16.
- Phones get Pocket Rave in both orientations: song info, the shader (tap to play), the waveform.
- Requires a WebGPU-capable browser: current Chrome, Edge or Safari on desktop; Safari on iOS/iPadOS 26 or later.

---

## V0.3.0

- Shaders receive raw Apple Music Understanding values: loudness in LUFS, pace, key at the playhead, beat and bar position.
- The "break" signal, which was a guess from section length, is removed.

---

**END OF RELEASE NOTES**

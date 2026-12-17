# Behringer X-Touch One surface module: spec

Started 15 Dec 2026. Nothing built yet. **Write back to `rebels/ROADMAP.md`** (standing rule, 16 Nov). Read both docs before writing them. Logging here is not a go: every build or code change needs Nige's go to a specific question.

## Agreed decisions (15 Dec)

- **Companion surface module**, built the same way as the APC and Intech Grid surfaces (Companion 5 surface API, `@julusian/midi`, GitHub Actions build, self-publishing CI on a version bump).
- **Repo:** `nisted/companion-surface-behringer-xtouch-one` (public, empty; made by Claude in the browser, 16 Dec, on Nige's go).
- **Test unit:** a borrowed X-Touch One (not Nige's own).
- **Connection:** USB only (the X-Touch One has no Ethernet or 5-pin MIDI).
- **Mode:** Mackie Control (MC). Companion drives the motor fader, every LED, the scribble strip and the timecode display.
- **Scribble strip (2 lines x 7 characters):** surface setting picks the source: an expression/variable per line, a chosen Companion button's text, or page name and number.
- **Timecode display:** same choice as the scribble strip (expression/variable, a button's text, or page number).
- **Motor fader:** sends its value like the Grid/APC faders (rotate left/right plus a surface variable), and the motor follows a value set by expression (e.g. a desk level). Touching the cap holds the motor so it doesn't fight the hand.
- **Fader range:** configurable min/max on the surface settings page, default 0-127 (matches existing fader presets). MC sends 14-bit internally.
- **Fader touch:** motor hold only, not its own Companion button.
- **Level meter** (SIG to CLIP strip): driven by a surface setting that takes a variable or expression, e.g. a desk or OBS level (16 Dec). Scaling to the meter's LEDs to be worked out on the unit.
- **Footswitch:** its own Companion button.
- **Every button, the jog wheel and the encoder** are Companion controls laid out like the panel; follows pages like a Stream Deck. Jog wheel and encoder: rotate left/right.
- Rebel standards apply: crew notice on the surface integration, help and settings pages; tooltips on every setting; expressions/variables wherever the surface API allows; help with trigger screenshots; house voice only in help and info boxes.

## The unit (from Nige's photo, 16 Dec)

- Shows **MC** on the Assignment display, so it's already in Mackie Control mode.
- **34 buttons** (matches Behringer's count): BPM/TIME, MASTER; Channel SELECT, MUTE, SOLO, REC; F1-F6; Transport MARKER, NUDGE, CYCLE, DROP, REPLACE, CLICK, SOLO; REW, FF, STOP, PLAY, REC; Fader Bank left/right; Channel left/right; navigation up/down/left/right and centre (zoom); SCRUB.
- **Rotary encoder** top left, with the **scribble strip LCD** under it (blue backlit).
- **7-segment display:** 2-digit Assignment plus a 10-digit timecode readout (SOLO / HOURS / MINUTES / SECONDS / FRAMES, or BARS / BEATS / SUB DIVISION / TICKS). Looks like the standard MC layout.
- **Level meter** LED strip beside the fader (SIG to CLIP).
- Jog wheel with a lit blue ring.

## Not sure (flagged, to check on the borrowed unit)

1. **Exact MC note/CC map** for the X-Touch One's 34 buttons, jog wheel, encoder, footswitch and fader touch: to be taken from Behringer's MC documentation, then checked on the unit.
2. **Scribble strip:** whether the One's LCD responds to the standard Mackie LCD SysEx (channel 1 of the strip) and whether its backlight colour can be set.
3. **Timecode display:** how many digits the One has and whether it takes the standard MC timecode CCs.
4. **Button LEDs:** assumed single colour (lit for any non-black Companion colour); any flashing state in MC not confirmed.
5. **Switching the unit into MC mode:** done on the unit itself (power-up mode select); the module can't do it. Help to explain.
6. **Settings that take expressions:** surface settings pages may not take expressions (same open question as the Grid surface's "settings pattern for surfaces").

## Still to do

1. **Build 0.1.0 in Claude Code on Nige's PC** (decided 16 Dec): the borrowed unit is plugged into the PC, so Claude Code there can read the unit live and settle the "Not sure" items while building. This spec is in the repo as `SPEC.md`; keep both copies in step.
2. Test on the borrowed unit: every control, LEDs, fader motor and touch, scribble strip, timecode display, page following.
3. Into the Rebels bundle; Bitfocus surface submission route (see `modules/PUBLISHING.md`).

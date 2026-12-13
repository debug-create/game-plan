# REVERSE-ENGINEERED SECRETS — The CLUES3D "Focus Test" Viral Reels

> **Scope:** Full forensic teardown of 3 Instagram Reels / YouTube Shorts (`Video-83239.mp4`, `Video-36590.mp4`, `Video-97233.mp4`).
> **Method:** Multi-pass AI video analysis (narrative, animation, typography, sound design) + objective audio waveform analysis (librosa: RMS energy, onset detection, tempo) + frame-by-frame verification of opening/end states + ASR transcription attempt.
> **Confidence system:** Facts marked `[W]` = waveform-verified (measured from the actual audio signal), `[V]` = visually verified from extracted frames, `[M]` = model analysis (high-confidence AI interpretation), `[I]` = inference/reconstruction (best professional estimate).
> **ASR result:** All three videos contain **zero spoken words**. The entire hook/retention system is music + sound design + on-screen text. This is a deliberate, narration-free format.

---

## 1. THE FORMAT AT A GLANCE

| Property | Video-83239 | Video-36590 | Video-97233 |
|---|---|---|---|
| Internal title | FOCUS TEST #7 | FOCUS TEST #9 | CAN YOU KEEP UP (untitled variant) |
| Duration | 19.31s | 19.01s | 17.01s |
| Resolution / fps | 720×1280 (9:16) / 30fps | 720×1280 / 30fps | 720×1280 / 30fps |
| Codec / audio | H.264 + AAC 48kHz stereo | H.264 + AAC 48kHz stereo | H.264 + AAC 48kHz stereo |
| Mechanic | 4×4 grid, 16 orange cups, red ball | 3×3 grid, 9 red cups, yellow ball | 4×4 grid, 16 golden cups, white ball |
| Background | Teal/mint gradient | Purple gradient + blue round tray | Amber/brown "coffee" gradient + bronze tray |
| Hook text (0s) | KEEP YOUR EYES ON IT | EVERY CUP MOVES | CAN YOU KEEP UP / FOR 15 SECONDS? / LEVEL: IMPOSSIBLE + WATCH THIS BALL |
| Mid-roll re-hooks | none | none | "STILL WITH ME?" (~6s), "DONT LOOK AWAY" (~11s) |
| End CTA stack | FOLLOW FOR MORE / WHICH CUP? / COMMENT YOUR NUMBER / ANSWER IN THE NEXT FOCUS TEST | same | WHICH CUP? / ANSWER IN COMMENTS |
| Brand watermark | CLUES3D cube logo, bottom-center, from ~1–3.5s to end | same | same |
| Spoken narration | **none** | **none** | **none** |
| Tempo (measured) | ~110 BPM `[W]` | 125 BPM `[W]` | ~99–128 BPM `[W]` |
| Audio events (onsets) | 104 (5.4/sec) `[W]` | 75 (3.95/sec) `[W]` | 115 (6.76/sec) `[W]` |

All three are episodes of one machine: a **3D-rendered shell game ("which cup hides the ball?")** published by the same account (CLUES3D). It is a serialized, factory-produced engagement format — not a one-off creative video.

---

## 2. THE MASTER FORMULA (Shared DNA)

Every video runs the same 9-stage spine. Times given for a ~18s episode:

```
0.0–1.2s   1. COLD-OPEN HERO SHOT      extreme close-up of THE BALL (the prize object),
                                        glowing ring around it, one cup lifting to reveal it
0.0–1.2s   2. COMMAND TEXT             an order or dare aimed at the viewer
1.2–3.3s   3. PULL-BACK + COUNTDOWN    zoom out to full grid; big numerals 3→2→1 (~0.8s each)
~3.0–3.3s  4. IGNITION                 the single loudest audio hit of the video = game start
3.3–14s    5. ESCALATION WAVES         cup swaps in waves, accelerating, multi-cup,
                                        crossing paths, motion-blurred
   ~6s/11s 6. MID-ROLL RE-HOOKS        (optional) "STILL WITH ME?" / "DONT LOOK AWAY" pops
14–15.5s   7. DECELERATION + FREEZE    swaps wind down, grid stops dead — silence beat
15.5–16.5s 8. BADGE PAYOFF             numbered badges ripple onto every cup (0.1s stagger)
16.5–19s   9. CTA END CARD             WHICH CUP? + COMMENT YOUR NUMBER + ANSWER NEXT EPISODE
                                        music fades to silence → clean loop point
```

The genius is that **the viewer, not the video, does the work**. The reel is a test you either pass or fail — and failing costs you nothing except a comment and a rewatch.

---

## 3. FORENSIC BREAKDOWN — Video-83239 ("FOCUS TEST #7", 19.31s)

### 3.1 Shot-by-shot timeline `[V/M/W]`

| Time | Visual | Audio |
|---|---|---|
| 0.0–1.0s | Dark "hero shot": glossy red-orange ball on a dark pedestal, glowing yellow-green aura + white ring around it; cup lifting above it. Text: **KEEP YOUR EYES ON IT** (bold yellow caps, black outline). Moody vignette lighting — the darkest frame of the video | Instant full-level start `[W]`; shimmer/orb SFX + soft pop `[M]`; descending pitch-slide as if the ball drops `[M]` |
| 1.0–2.0s | Hard cut to the bright teal game scene. 4×4 grid of 16 orange cups assembles with pop-pop-pop placements; ball visibly placed under a left-side cup `[V]` | Placement pops, one per half-beat `[M]`; countdown ticks begin |
| 1.7–3.3s | Countdown badge "2" → "1" at bottom-center (large numerals) `[V]` | **Music thins to near-silence** `[W: energy drops to 0.00–0.10 of peak from 0.5–1.5s]`; clock-tick/woodblock per numeral `[M]` |
| **3.3s** | First cups begin swapping | **IGNITION — strongest hit of the entire track** (onset strength 21.5, the #1 peak) `[W]` |
| 3.3–8s | Readable single/adjacent swaps; viewer confidence builds ("I've got it") | Full groove enters: plucked marimba-style synth lead, four-on-the-floor kick, hats, sub bass `[M]`; whoosh per swap (the dominant SFX texture) `[M]` |
| 8–14s | **Peak difficulty**: 2–5 cups move simultaneously, crossing paths, motion-blur ghost trails make individual cups hard to track | Energy curve climbs from ~0.4 to ~0.85 of peak `[W]`; swap whooshes quantized to the grid |
| 14–17.5s | Swaps decelerate and thin out; anticipation | Energy holds high (0.7–0.9) `[W]` |
| 17.5s | Cups freeze in perfect 4×4 grid — total motion stop | Final "settle" thud; music dips `[M]` |
| 17.8–18.5s | Numbered badges 1–16 pop onto cups in a staggered ripple (white circles, black numerals) `[V]`; title swaps to **FOLLOW FOR MORE**; **WHICH CUP?** appears; CTA pill: **COMMENT YOUR NUMBER / ANSWER IN THE NEXT FOCUS TEST** (dark pill, yellow border, white + yellow text) `[V]` | Sparkle/ding micro-pops per badge; low thump + bright top on the text slam `[M]` |
| 18.5–19.3s | Freeze on the numbered grid (screenshot-worthy "guess card") | **Fast fade to silence** `[W: energy 0.43→0.23→0.12→0.05→0.01 across the last 1.25s]` — loop-ready ending |

### 3.2 Text card inventory (verbatim) `[V]`

1. **KEEP YOUR EYES ON IT** — 0.0–~1.2s, bold yellow all-caps with black outline (comic/poster display face, Luckiest Guy/Bangers family) — the command hook.
2. **FOCUS TEST #7** — ~1.3–17.5s, top-center (~12–15% height), same heavy display font, yellow fill + thick black stroke + drop shadow. Scale-bounce pop-in (overshoot ~110% → settle). Persistent through the whole shuffle (the series brand).
3. Countdown numerals — "2" (~1.7s), "1" (~2.5s), bottom-center, pop per numeral.
4. **FOLLOW FOR MORE** — ~17.6s→end, exact same slot and style as the title (a hard-swap replacement).
5. **WHICH CUP?** — ~18.0s→end, bottom-center, white fill + black outline, pop-in.
6. **COMMENT YOUR NUMBER / ANSWER IN THE NEXT FOCUS TEST** — ~18.3s→end, two lines inside a rounded pill (dark fill, yellow border): line 1 white, line 2 yellow.
7. Cup badges 1–16 — white circles, black bold numerals, staggered pop ~17.8–18.5s.
8. **CLUES3D** watermark + cube logo — bottom-center (~91% height), persistent.

### 3.3 Animation forensics `[M/V]`

- **Swap mechanics:** cups translate along grid lines (row/column/diagonal swaps) in ~0.8–1.5s cycles, fast ease-out, with **translucent motion-blur ghost trails** — this is the difficulty knob. Rigid-body motion, no squash-and-stretch, no character animation. Multiple cups move simultaneously in the late phase.
- **Fake-outs:** cups deliberately cross paths and briefly occlude the ball's cup.
- **Camera:** 100% locked after the opening cut. No zoom, no pan, no shake in the entire shuffle. The stillness of the camera vs. the chaos of the cups is the core visual tension.
- **Shot economy:** effectively 3 "shots" (hero shot → game scene → end-card state) in 19s. Zero cuts inside the shuffle — the retention comes from escalating motion, not cutting.
- **The payoff:** grid freeze → badge ripple (0.1s stagger, slight overshoot) → the reveal that the reveal never comes (no answer shown).

### 3.4 Measured audio structure `[W]`

- Tempo ~110 BPM; 104 onset events (5.39/sec).
- Energy curve (normalized, 0.25s buckets): starts 0.49 → collapses to 0.01–0.10 between 0.5–1.5s (the countdown suspension) → snaps to **1.00 at ~3.25s (IGNITION)** → sustained 0.3–0.9 groove with continuous upward drift → peak region 0.8–0.9 from 13–17s → hard fade 18.25s→end.
- Top onset-strength hits: 3.30s (21.5), 1.60s (16.6), 2.18s (17.7), 3.33s (11.3) — the loudest moments are compressed into the setup window 1.6–3.3s, i.e., the countdown is louder than the game it announces, because silence-then-hit is the trick.

---

## 4. FORENSIC BREAKDOWN — Video-36590 ("FOCUS TEST #9", 19.01s)

### 4.1 Shot-by-shot timeline `[V/M/W]`

| Time | Visual | Audio |
|---|---|---|
| 0.0–1.2s | Extreme close-up: center cup lifted, glossy yellow ball revealed in a white-ring socket on a blue round table; text **EVERY CUP MOVES** stamps in. Purple wall behind, directional light beams across the tray | Full-level cold open `[W]`; soft whoosh matching the pull-back; pop/thud on the title stamp `[M]` |
| 1.2–1.3s | Fast dolly/zoom-out reveals full 3×3 grid of 9 red cups on the blue tray in purple space. Title crossfades **EVERY CUP MOVES → FOCUS TEST #9** (both visible ~0.3s mid-transition — a crossfade title swap, not a cut) | Downbeat lands exactly as the board reveal completes `[M]` |
| 0.9–3.3s | Countdown **3 → 2 → 1** (~0.8s per numeral, bottom-center, scale-bounce pops) | Chime + tick per numeral, music thins `[W: energy dips to 0.00–0.01 at 0.5–1.2s and again ~2.5s]` |
| **3.04s** | Countdown ends; logo **CLUES3D** fades in; first cups lift | **IGNITION — the strongest hit of the track (onset strength 26.3)** `[W]`; riser resolves on the beat |
| 3.5–16.5s | ~8 shuffle waves. Cups pop up ~15% of height, slide on curved/straight paths (0.6–0.9s per swap), reseat with slight squash + overshoot. Waves overlap; some cups travel diagonally across half the board. **False endings**: grid snaps back to a perfect still 3×3 at ~6.0s, ~12.2s, ~16.5s — three "is it over?" beats | Sliding/patting SFX chain per movement — the cups ARE the percussion `[M]`; groove deliberately never escalates to a drop (it must not distract from tracking); energy plateaus ~0.5–0.9 and builds to 1.00 at ~16.75s `[W]` |
| 16.5–18.1s | Shuffle stops for good; badges 1–9 pop on (black circles, white ring, white numerals); the top-right badge renders highlighted/white — a subtle cue/tease | Settle clicks; impact/stamp hit on the badges `[M]` |
| 18.1–19.0s | End card: **FOLLOW FOR MORE** (title slot) / **WHICH CUP?** / pill: **COMMENT YOUR NUMBER / ANSWER IN THE NEXT FOCUS TEST** `[V]` | Double pop + low thud on the text stamps; music resolves and decays `[W: energy 0.72→0.78→0.43→0.23→0.13→0.04→0.00 over the last ~1.75s]` |

### 4.2 What makes this episode different `[M]`

- **The math is friendlier:** 9 cups (3×3) instead of 16 — easier to track, so a larger share of viewers *think* they have the answer → more confident comments → more replies/arguments.
- **False endings** are this episode's signature retention device: the still-grid beats at 6s/12s/16.5s each whisper "done?" and then the motion resumes. Watch time is stolen in 1-second increments.
- **Smooth ease-in-out** swap easing (vs. the snappier 83239) gives a more hypnotic, ASMR-adjacent quality.
- Only 2 actual "shots" in 19s (macro reveal + locked wide) and **zero hard cuts** — the entire reel is one continuous camera take after the opening zoom.

### 4.3 Measured audio structure `[W]`

- Tempo 125 BPM exactly; 75 onsets (3.95/sec — the "sparsest" of the three, matching the smoother motion style).
- Strongest hits: 3.04s (26.3 — ignition), 1.34s (16.6), 1.79s (17.0), 2.46s (14.9) — again, the countdown window carries the loudest events; the body groove stays mid-energy so it never competes with the puzzle.
- Two measured silence dips (0.5–1.2s, ~2.5s) bracketing the countdown numerals — "suspension, hit, suspension, bigger hit."

---

## 5. FORENSIC BREAKDOWN — Video-97233 ("CAN YOU KEEP UP", 17.01s)

### 5.1 Shot-by-shot timeline `[V/M/W]`

| Time | Visual | Audio |
|---|---|---|
| 0.0–1.0s | Close-up: center cup lifted, glowing white ball in a golden ring, warm spotlight on a bronze tray. **Full challenge stack on screen:** CAN YOU KEEP UP (KEEP UP in blue) / FOR 15 SECONDS? / LEVEL: IMPOSSIBLE (red-outline pill + five red dots ●●●●●) / WATCH THIS BALL (blue pill + big blue 3D arrow pointing at the ball) `[V]` | Cold open + whoosh; **strongest hit of the whole video fires at 0.64s** `[W: onset strength 21.6 — the earliest ignition of the three]` |
| 0.64–2.0s | Fast zoom-out to full 4×4 golden-cup grid; one cup glows as the persistent "beacon" anchor; CLUES3D watermark fades in | Second big hit 1.54s (19.2) `[W]`; swaps begin ~1.5–2.0s |
| 2.0–14.5s | Continuous high-speed shuffle: 2–4 swaps/second, snappy short ease-in/ease-out slides, small hop arcs, motion-blur ghosts. No wave structure — one escalating barrage. Fastest/chaotic peak 9.5–13s | Densest SFX layer of the three: 115 onsets, 6.76/sec `[W]`; energy climbs almost monotonically 0.4 → 0.94 |
| **6.0–6.6s** | **STILL WITH ME?** pops bottom-center (dark bold caps, quick in/out) | Accent stab lands at 6.21s `[W: onset 8.4]` |
| **11.0–11.6s** | **DONT LOOK AWAY** pops, same style | Accent stab `[M/W: onsets in the 11s region]` — placed exactly at the historical mid-video drop-off point |
| 14.5–15.0s | Swaps stop; board freezes | Quick duck/breath in the music `[M]` |
| 15.0–16.0s | Badges 1–16 ripple on (blue circles, white ring, navy numerals); **one badge (cup 4, top area) glows yellow/highlighted** — a deliberate tease `[V]` | Bass lock-in thunk at ~15.1s; sparkle/ding per badge; energy peak 1.00 at ~15.25s `[W]` |
| 16.0–17.0s | End card: **WHICH CUP?** (white) + **ANSWER IN COMMENTS** (blue, flanked by two blue down-arrows) — no follow CTA, no pill this time `[V]` | Final hit then **fast fade to true silence** `[W: 0.65→0.33→0.19→0.13→0.08→0.03→0.00]` — the cleanest loop of the three |

### 5.2 What makes this episode different `[M/V]`

- **Challenge/ego framing replaces the series title.** No "FOCUS TEST #N" — instead a direct dare with a time promise ("FOR 15 SECONDS?") and difficulty priming ("LEVEL: IMPOSSIBLE" + 5-dot meter). This is the strongest hook of the three videos because it makes the failure personal.
- **Mid-roll re-hooks** ("STILL WITH ME?", "DONT LOOK AWAY") are placed at ~6s and ~11s — precisely the points where short-form retention curves historically sag. They arrive as text-pop + audio stab double-hits.
- **The beacon:** one cup glows continuously, giving the eye a false anchor — it looks helpful but is actually a distractor (or a hint — the ambiguity itself drives comment debate).
- **Densest audio** (6.76 events/sec) matches the most aggressive visual tempo: swap rate and SFX rate are the same dial.
- The highlighted badge on the end card keeps the answer ambiguous even at the last frame — "is cup 4 the answer or a troll?" → comments.

---

## 6. THE AUDIO HOOKING SYSTEM (cross-video deep dive)

This is the most engineered layer of the format. Measured, the audio follows a **5-phase architecture** in all three videos:

```
PHASE 1 — COLD HIT (0.0–0.5s)      sound at FULL level on frame 1. No fade-in, no dead air.
                                   [W: first_sound_at = 0.00s in all three]
PHASE 2 — SUSPENSION (0.5–3.0s)    music collapses to near-silence (measured 0.00–0.10 of
                                   peak) while the countdown ticks. The contrast primes
                                   the biggest possible response to what comes next.
PHASE 3 — IGNITION (~3.0–3.3s)     the SINGLE STRONGEST HIT of the entire track fires as
                                   the game starts. [W: onset-strength #1 at 3.30s / 3.04s;
                                   in the challenge-variant video it fires even earlier, 0.64s]
PHASE 4 — THE LADDER (3.3–15s)     sustained groove whose energy climbs continuously
                                   (measured: ~0.4 → ~0.9–1.0). Every visual movement has a
                                   sound: whoosh per swap, tick per badge, stab per text pop.
                                   Onset density 4–7 events/sec. No drop, no chorus —
                                   the puzzle is the drop.
PHASE 5 — PEAK + RELEASE (15–19s)  energy peaks at the badge/CTA moment, then a fast,
                                   deliberate fade to silence (measured ~1–1.75s tail) so
                                   the loop restart lands like a fresh hit.
```

### 6.1 Measured audio facts `[W]`

| Metric | 83239 | 36590 | 97233 |
|---|---|---|---|
| Tempo (librosa) | 110.3 BPM | 125.0 BPM | 98.7 BPM* |
| Total onset events | 104 | 75 | 115 |
| Events per second | 5.39 | 3.95 | 6.76 |
| First sound | 0.00s | 0.00s | 0.00s |
| Loudest event (ignition) | 3.30s | 3.04s | 0.64s |
| Pre-ignition silence dip | 0.5–1.5s | 0.5–1.2s + ~2.5s | 0.75–1.25s |
| Energy peak location | ~13–17s | ~16.75s | ~15.25s |
| Ending | fade to ~0 over 1.25s | fade to 0 over 1.75s | fade to 0 over 1.25s |

*The 98.7 BPM librosa estimate on 97233 is likely halved/doubled against a true ~125 grid given its 16th-note SFX density — treat the tempo family as **110–128 BPM**.

### 6.2 The sound design inventory `[M]`

- **Music bed:** bright, playful, plucky electronic — marimba/pizzicato-style synth lead, four-on-the-floor soft kick, tight claps on 2/4, 8th/16th hats, sub-bass, sidechained pads. Major key (83239, 36590) or minor-key "competitive hype" (97233). Library/licensed "satisfying game" genre — not a trending pop audio, which means **zero copyright risk and full control of the edit grid**.
- **SFX per event (the sync layer):**
  - orb shimmer / soft pop → ball reveal (0s)
  - descending pitch-slide → ball drop / cup covering
  - pop-pop-pop → grid assembly (half-beat spacing)
  - clock tick / woodblock / chime → each countdown numeral
  - riser → end of countdown
  - filtered whoosh → EVERY cup swap (dozens per video; this is the percussion)
  - settle click/thud → cups reseating, final freeze
  - sparkle/ding (staggered) → each numbered badge pop
  - low thump + bright top → CTA text slam
- **Key discipline:** the groove never escalates into a drop or chorus during the shuffle. The music's only job is to stay out of the way of the puzzle while pacing it. The "drop" is the reveal freeze — and even that is quiet, because the payoff is cognitive, not musical.

### 6.3 The sync rules (beat-matching) `[M/W]`

1. Frame-1 downbeat = the hero shot. The world "lands" on beat 1.
2. Countdown numerals quantized to the pulse (~0.8s spacing = 8th notes at ~110–125 BPM).
3. Every swap whoosh lands on an 8th/16th subdivision — the cup movements are literally the drum pattern.
4. Text pops (titles, mid-rolls, CTA) each get an accent stab exactly on their visual frame.
5. The ignition hit and the badge-ripple are the two loudest design moments: the start gun and the final bell.
6. The ending fades to silence so the loop restart hits at full level — the replay is *heard* as a new event.

### 6.4 Why no narration is a feature, not a saving `[M]`

- Zero language barrier → global reach from one render.
- Nothing to mute: the video works 100% with sound off (text carries everything) AND 100% with sound on (SFX carries the pacing).
- No voice = no personality dependency = the format is infinitely cloneable and scalable by one operator.
- The "voice" of the account is consistency: same sound family, same structure, same CTA — recognizable within 0.5 seconds.

---

## 7. THE ANIMATION COMPULSION SYSTEM (why you physically cannot look away)

### 7.1 The mechanic is the message

The shell game is a **cognitive load machine**. Watching it triggers:
- **Orienting response** (sudden motion + sound at 0s — reflexive attention capture).
- **Object permanence tracking** — the human visual system cannot NOT try to follow a moving target. The format weaponizes a pre-attentive reflex.
- **Sunk-cost escalation** — after 5 seconds of tracking, quitting means admitting you lost. After 10 seconds, you're emotionally invested in your answer.
- **Zeigarnik effect** — the video ends without the answer; the unfinished task itches. Resolution is one comment (or the next episode) away.

### 7.2 The difficulty dial (engineering) `[M/V]`

The creator tunes perceived difficulty with these levers, in order of use:
1. **Grid size:** 3×3 (easy, mass-market) vs 4×4 (hard, comment-argument generator).
2. **Swap speed:** 0.6–0.9s per swap (readable) down to 2–4 swaps/second (chaos).
3. **Simultaneity:** single adjacent swaps → 2–5 cups moving at once.
4. **Path crossing:** cups deliberately occlude each other mid-swap.
5. **Motion-blur ghost trails:** after-images that smear identity.
6. **The decoy:** a glowing "beacon" cup (97233) that looks like help but functions as a distractor (or an ambiguous hint).
7. **Acceleration curve:** every episode gets faster toward the middle (peak ~9.5–14s), then decelerates — the shape of a tension arc.

Target difficulty: **most viewers should be ~60–80% confident and ~40–60% correct.** Too easy = no comments. Too hard = no engagement, just exits. The 3×3 episode (36590) is the "everyone plays" variant; the 4×4 episodes are the "everyone argues" variants.

### 7.3 False endings `[V/M]`

36590 freezes to a perfect grid three times (~6s, ~12.2s, ~16.5s) before the real end. Each freeze is a 0.5–1s "is it over?" beat that resets attention. This is the animation equivalent of a fake-out chorus — and it also creates natural pause points where the eye re-centers on the grid.

### 7.4 Camera discipline `[V/M]`

- **One camera move per video, max** — the opening pull-back reveal. After that: locked. Motion belongs to the objects, never the camera. A moving camera would make tracking harder and feel unfair; a locked camera makes failure feel like *your* fault.
- The opening macro shot does double duty: it's the hook (close-up of the prize) and the tutorial (this is the ball, it starts here).

### 7.5 The reveal choreography `[V/M]`

- Freeze (0.3–0.5s of pure stillness — the longest still moment of the video).
- Badge ripple: numbered circles pop on with ~0.1s stagger, slight overshoot, ding per badge. Reads like a slot-machine payoff.
- Numbered badges convert an impossible-to-describe answer ("the cup that ended up sort of middle-left?") into a one-digit comment. **This is the single most important comment-friction reducer in the format.**

### 7.6 Rendering style `[V/M]`

- Clean glossy 3D (Blender/C4D "hyper-casual mobile game" aesthetic): matte-plastic cups, soft specular highlights, ambient occlusion contact shadows, even high-key "toy commercial" lighting.
- Saturated complementary palettes: teal bg/orange cups, purple bg/red cups, amber bg/gold cups (the ball is always the highest-contrast element in frame).
- No grain, no vignette (except the moody opening shot), no photorealism — a clean, frictionless, "satisfying" surface that rewards staring.

---

## 8. THE TEXT SYSTEM

### 8.1 Typography rules `[V]`

- One display family per account: heavy, rounded/condensed comic-poster all-caps (Luckiest Guy / Bangers / Archivo Black family).
- Always: fill + thick black stroke + soft drop shadow. Fill colors limited to white, yellow-gold, and one brand accent (blue).
- On-screen cards are ≤6 words (the challenge stack in 97233 is the extreme: 4 stacked cards, still ≤5 words each).
- Text pops in with scale-bounce (overshoot ~110% → settle), never fades in. Fades read as passive; pops read as events.

### 8.2 The card slots (a fixed layout grid) `[V]`

| Slot | Position | Used for |
|---|---|---|
| Title slot | top-center, ~12–15% height | series title → swaps to FOLLOW FOR MORE at the end |
| Challenge stack | upper third, under title | CAN YOU KEEP UP / FOR 15 SECONDS? / LEVEL pill (97233 only) |
| Pointer pill | mid-right + 3D arrow | WATCH THIS BALL (97233 only) |
| Countdown | bottom-center, ~72–78% | 3 → 2 → 1 numerals |
| Mid-roll | bottom-center, ~75% | STILL WITH ME? / DONT LOOK AWAY (97233 only) |
| CTA stack | bottom, ~80–95% | WHICH CUP? + comment pill |
| Watermark | bottom-center, ~91% | CLUES3D logo, persistent |

Everything lives in the vertical middle band of the 9:16 frame — clear of the platform UI (caption at the bottom, action rail on the right).

### 8.3 The CTA stack (verbatim) `[V]`

```
FOLLOW FOR MORE            ← top slot swap at the end (83239, 36590)
WHICH CUP?                 ← the question
COMMENT YOUR NUMBER        ← the explicit command (white, in pill)
ANSWER IN THE NEXT FOCUS TEST  ← the open loop (yellow, in pill)
```
97233 variant: `WHICH CUP? / ANSWER IN COMMENTS` + down-arrows (drops the follow CTA entirely — a purer comment-optimization test).

---

## 9. THE PSYCHOLOGY STACK (why it works on humans)

| Layer | Mechanic | Effect |
|---|---|---|
| Reflex | Cold open: loud hit + macro ball + glow ring at 0.0s | Orienting response; scroll stops before cognition |
| Instruction | Command text: "KEEP YOUR EYES ON IT" / "WATCH THIS BALL" | Explicit task assignment; the video tells you what to do |
| Challenge | "CAN YOU KEEP UP FOR 15 SECONDS?" / "LEVEL: IMPOSSIBLE" | Ego involvement; quitting = admitting failure |
| Tension | Countdown in near-silence | Anticipation gap; the brain predicts the hit |
| Work | 11–13 seconds of active tracking | Sunk cost; attention becomes investment |
| Doubt | Motion blur, crossing paths, decoy beacon | Manufactured uncertainty → the need to verify |
| Payoff | Freeze + badge ripple | Micro-satisfaction; the "slot machine" moment |
| Open loop | No answer revealed; "ANSWER IN THE NEXT FOCUS TEST" | Zeigarnik effect; comments as self-therapy |
| Social proof | Comment section full of numbers and arguments | New viewers see engagement → watch → comment |
| Habit | Series numbering (#7, #9...) | Appointment viewing; profile visits; follows |

### 9.1 The comment funnel (the actual KPI)

The format converts attention into comments with the lowest possible friction:
1. The answer is pre-formatted — a single digit (1–16).
2. Confidence is manufactured by the difficulty tuning (~half of viewers are wrong, but ~all are confident).
3. Wrong answers get corrected by other commenters → threads → algorithm reads "active comment section" → wider distribution.
4. "ANSWER IN THE NEXT FOCUS TEST" delays resolution past this video — the follow is the only way to close the loop.

### 9.2 The replay funnel

- The fade-to-silent ending makes the loop restart feel like a fresh cold-open hit `[W]`.
- Ambiguous outcomes ("did I actually track it?") drive immediate rewatch — and rewatch is one of the strongest ranking signals on Reels/Shorts.
- The visual rhyme (ends on the same grid it started with) makes the loop nearly seamless.

---

## 10. THE PRODUCTION SYSTEM (how it scales)

This is not a creator editing videos — it's a **template factory** `[M]`:

- The scenes are procedurally generatable: grid size, palette, ball/cup colors, and swap sequence are parameters. A Python/Blender script with a seeded random shuffle can produce unlimited unique episodes.
- Text cards are a fixed layout system (Section 8.2) with swap-in copy.
- Audio is one licensed/library genre bed + a fixed SFX map (Section 6.2), beat-matched once as a template.
- Episodes differ along exactly four axes: **grid size (difficulty), palette (novelty), hook copy (test), CTA stack (test)**. Everything else is frozen — that's what makes the format both instantly recognizable and cheap to iterate.
- The account runs A/B tests transparently: 97233 (challenge stack + mid-rolls + no follow CTA) vs 83239/36590 (series title + follow CTA) is a live experiment on hook style and CTA load.

---

## 11. WEAKNESSES / HOW TO BEAT THIS FORMAT

1. **No answer = trust debt.** Viewers eventually notice the answer never comes in-video (it's always "next episode"). An honest variant that reveals the answer after the CTA (e.g., a 1-second flash) could capture the trust-sensitive audience.
2. **Format fatigue.** The genre is saturated; differentiation must come from mechanic novelty (new objects, physics, story) rather than palette swaps.
3. **Zero brand depth.** CLUES3D is a watermark, not a personality. A face/voice layer would raise loyalty ceilings but break the scalability — a hybrid (e.g., a mascot that reacts to your failure) is the obvious evolution.
4. **The 4×4 grid is close to the difficulty ceiling.** Beyond it, engagement collapses into noise; future difficulty must come from new mechanics (moving grid, cup swaps mid-reveal, two balls), not more speed.

---

## 12. VERIFICATION APPENDIX

- Waveform analysis: librosa 0.10.2 — RMS envelope (50ms/0.25s buckets), onset detection + strength, tempo estimation, per-file: `/home/z/my-project/work/audio-features.json`.
- Frame verification: 1fps contact sheets + final-frame and opening-frame extraction, cross-checked via vision model (3 independent passes).
- ASR: z-ai speech-to-text on all three audio tracks → empty transcripts (confirms narration-free design).
- Duration/codec data: ffprobe.
- Reference ecosystem: `github.com/Jakeschincariol/instagram-agent-skill` (26 hook formulas, hook scoring, beat-sheet timing rules) — used to structure the companion playbook.

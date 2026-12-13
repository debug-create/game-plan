# VIRAL REELS / YT SHORTS — LLM PRODUCTION PLAYBOOK

> **What this file is:** A complete operating system for an LLM (or LLM-driven agent) to design, script, and produce viral short-form vertical videos in the "interactive challenge" format (the CLUES3D "Focus Test" family: shell games, tracking puzzles, attention tests). It is reverse-engineered from three verified viral specimens and structured to be dropped into a system prompt or skill folder.
> **Companion file:** `REVERSE_ENGINEERED_SECRETS.md` (the forensic evidence this playbook is derived from — read it when you need the "why").
> **Reference ecosystem:** `github.com/Jakeschincariol/instagram-agent-skill` (hook formulas + scoring + beat timing). This playbook is designed to plug into that skill set.

---

## PART 0 — OPERATING RULES FOR THE LLM

When you (the LLM) are asked to create a reel/short with this playbook:

1. **Never break the format contract** (Part 1) unless the user explicitly asks.
2. **Produce all four deliverables every time:** (a) beat sheet, (b) on-screen text card list, (c) audio design spec, (d) AI-generation prompts (visual + music) or manual edit spec.
3. **No narration.** This format is text + music + SFX. Do not write a voiceover. Do not add TTS. If the user insists on voice, that is a different format — say so.
4. **Every timing claim must come from the beat sheet.** Do not eyeball.
5. **One idea per video.** One mechanic, one question, one CTA stack.
6. **Never fabricate engagement claims** ("10M views") in the video text. Challenge copy must be about the viewer's skill, not fake social proof.
7. **Numbers over adjectives** in all text cards ("15 SECONDS", "16 CUPS", not "a few seconds", "lots of cups").
8. **The answer is never revealed.** The open loop IS the product. Reveal = the next episode.

---

## PART 1 — THE FORMAT CONTRACT (non-negotiable specs)

| Spec | Value |
|---|---|
| Aspect / resolution | 9:16, 720×1280 minimum (export 1080×1920 if source allows) |
| Frame rate | 30fps |
| Duration | **15–20 seconds** (sweet spot measured: 17–19.3s) |
| Audio | Music bed + SFX only. NO voiceover, NO dialogue |
| Structure | Single mechanic, single continuous scene after the opening shot |
| Camera | One move allowed (opening pull-back), then LOCKED |
| Text | On-screen cards, ≤6 words each, burned in |
| Ending | Numbered/labelled answer state + CTA stack + music fade to silence |
| Loop | Final frame must visually rhyme with frame 1 |

---

## PART 2 — THE 9-BEAT BLUEPRINT

Timings assume an 18s episode. Scale ±15% for 15–20s. Every beat has a **job**, a **visual**, an **audio**, and a **failure mode**.

### BEAT 1 — COLD-OPEN HERO SHOT (0.0–1.2s)
- **Job:** Stop the scroll before cognition. Show the PRIZE OBJECT in glory.
- **Visual:** Extreme close-up of the trackable object (the ball), glowing ring/aura around it, one container lifting to reveal it. Slightly moody/darker lighting than the rest of the video.
- **Text:** The COMMAND card (see hook library, Part 6).
- **Audio:** Full-level music from frame 1.00s (measured: first sound at exactly 0.00s in all specimens). A shimmer/pop SFX on the object + the hook stab.
- **Failure mode:** fade-in, dead air, a logo, or a wide establishing shot. Any of these = the scroll wins.

### BEAT 2 — PULL-BACK REVEAL (1.2–2.0s)
- **Job:** Context drop — "this is a game board" — and the implicit dare.
- **Visual:** Fast dolly/zoom-out from macro to the full grid/board. The whole playing field lands in one move.
- **Text:** Title card swaps in (crossfade ~0.3s): series name OR challenge stack.
- **Audio:** Downbeat lands exactly when the board reveal completes. Placement pops if objects assemble.
- **Failure mode:** cutting instead of zooming (a cut wastes the reveal energy); revealing the board slowly.

### BEAT 3 — COUNTDOWN SUSPENSION (2.0–3.3s)
- **Job:** Prime the ignition. Create the silence the hit needs.
- **Visual:** Big numerals 3 → 2 → 1, bottom-center, ~0.8s each, scale-bounce pop each.
- **Audio:** **Music drops to near-silence** (measured: energy falls to 1–10% of peak). One tick/chime per numeral. This is the quietest moment of the video — deliberately.
- **Failure mode:** keeping the groove at full energy through the countdown (kills the ignition contrast); skipping the countdown (loses the anticipation gap).

### BEAT 4 — IGNITION (3.0–3.3s)
- **Job:** Fire the starting gun.
- **Visual:** First movement of the mechanic begins.
- **Audio:** **The single strongest hit of the entire track** (measured: onset-strength #1 at 3.04–3.30s in two specimens; the challenge-variant fires it at 0.64s instead). Riser through the countdown resolves HERE.
- **Failure mode:** a soft entrance to the game. The game must START, not begin.

### BEAT 5 — ESCALATION WAVES (3.3–14s)
- **Job:** Make the viewer work. Steal 10 seconds of undivided attention.
- **Visual:** The mechanic runs in waves (structured episodes) or one accelerating barrage (challenge episodes). Speed curve: readable → chaotic (peak ~9.5–14s) → decelerating. 2–5 objects move simultaneously at peak. Paths cross. Motion-blur trails on.
- **Audio:** Sustained groove, energy climbing from ~40% to ~90% (measured). One whoosh SFX per movement — **the movements ARE the percussion.** No drops, no chorus: the music must never outshine the puzzle.
- **Optional re-hooks:** at ~6s and ~11s (the historical mid-video retention sag points), pop a mid-roll card ("STILL WITH ME?", "DONT LOOK AWAY") with an accent stab. Use for challenge episodes; skip for gentle/hypnotic episodes.
- **Failure mode:** monotone tempo (no escalation = boredom); music escalating into a drop (distraction = lost tracking = unfair feeling).

### BEAT 6 — FALSE ENDINGS (inside Beat 5, at ~33% and ~66%)
- **Job:** Reset attention; whisper "is it over?"
- **Visual:** The board snaps to a perfect still grid for 0.5–1s, then motion resumes. Use 2–3 times max.
- **Audio:** Percussion dips/thins for the freeze beat, then re-enters.
- **Failure mode:** freezing without a "false" tell — viewers actually leave. The freeze must always resolve back into motion until the TRUE freeze in Beat 7.

### BEAT 7 — THE TRUE FREEZE (14–15.5s)
- **Job:** The longest stillness of the video — the held breath.
- **Visual:** All motion stops dead. Perfect grid. 0.3–0.5s of pure stillness.
- **Audio:** Music ducks/holds. A single settle-click or low thunk.
- **Failure mode:** freezing and instantly cutting to the end card — you lose the payoff beat that makes hearts race.

### BEAT 8 — BADGE PAYOFF (15.5–16.5s)
- **Job:** Convert the puzzle into an answerable question. Slot-machine satisfaction.
- **Visual:** Numbered badges ripple onto every object (~0.1s stagger, slight overshoot). Optional: one badge subtly highlighted/glowing (the decoy/hint tease — drives comment debate).
- **Audio:** Sparkle/ding per badge, landing like a drum fill. Then the CTA slam: low thump + bright top.
- **Failure mode:** badges fading in (must POP); numbering that requires counting position instead of reading a digit.

### BEAT 9 — CTA END CARD + LOOP RELEASE (16.5s–end)
- **Job:** Convert attention into comments, follows, and replays.
- **Visual:** Final text stack (Part 8). The numbered board is the end card — no separate "subscribe" screen. Screenshot-worthy.
- **Audio:** Energy peaks at the CTA moment (measured: peak energy lands 15.25–16.75s), then a **fast fade to silence over the final 1–1.75s** (measured). Silence at the last frame so the loop restart hits like a fresh cold-open.
- **Failure mode:** music cutting abruptly without fade (jarring loop seam); music continuing to the last frame (replay restart feels muted).

### Beat sheet template (fill this in every time)

```
EPISODE: [series name / #]           TARGET LENGTH: [15-20]s
MECHANIC: [trackable-object game]    DIFFICULTY: [easy 3x3 | standard 4x4 | hard variant]
PALETTE: [bg / objects / ball / accent]

t=0.00  HOOK CARD: [command text]           SFX: [shimmer + stab]
t=0.00  HERO SHOT: [macro object reveal]
t=1.20  PULL-BACK → full board               AUDIO: downbeat on reveal
t=1.70  COUNTDOWN 3 (tick)
t=2.50  COUNTDOWN 2 (tick)   [music → near silence]
t=3.30  COUNTDOWN 1 (tick)
t=3.30  IGNITION — first move                AUDIO: STRONGEST HIT + riser resolve
t=3.30  WAVES BEGIN (speed: 0.9s/swap → 0.3s/swap by t=10)
t=6.00  [optional] MID-ROLL CARD + stab
t=11.00 [optional] MID-ROLL CARD + stab
t=14.50 DECELERATION →
t=15.00 TRUE FREEZE (0.4s stillness)         AUDIO: settle thunk
t=15.20 BADGE RIPPLE 1..N (0.1s stagger)     AUDIO: ding per badge
t=16.20 CTA SLAM                             AUDIO: thump + bright top
t=17.00 FADE TO SILENCE (1.0-1.75s tail)
END [duration]s
```

---

## PART 3 — AUDIO DESIGN SPEC

### 3.1 Music bed selection rules
- **Tempo:** 110–128 BPM (measured family: 110, 125, ~125).
- **Genre:** bright plucky electronic / "satisfying game" library music. Think marimba-style synth lead, soft four-on-the-floor kick, tight claps, 8th/16th hats, sub-bass, sidechained pads.
- **Mood:** major key playful (standard episodes) or minor-key "competitive hype" (challenge/IMPOSSIBLE episodes).
- **Licensing:** use library/original music (trending audios add copyright risk and force the edit to the audio's structure; this format needs the opposite).
- **Structure requirement:** the track must survive being quiet for 1.3s and loud for 13s. Pick a groove loop, not a song.

### 3.2 The 5-phase audio architecture (measured — do not deviate)

```
P1 COLD HIT     0.0–0.5s    full level at frame 1.00
P2 SUSPENSION   0.5–3.0s    near-silence (1–10% energy) + countdown ticks
P3 IGNITION     ~3.0–3.3s   strongest hit of the video (riser resolves here)
P4 LADDER       3.3–15s     groove climbing 40% → 90% energy; SFX-per-movement
P5 PEAK+RELEASE 15–19s      peak at CTA, fast fade to silence (1–1.75s tail)
```

### 3.3 SFX map (assign one sound per event — this is mandatory)

| Event | SFX | Sync |
|---|---|---|
| Hero object reveal (0s) | shimmer/orb sparkle + soft pop | frame 1 |
| Ball placement/drop | descending pitch-slide or thunk | on the visual contact frame |
| Board/grid assembly | pop-pop-pop (half-beat spacing) | one per object placement |
| Countdown numeral | tick/woodblock/chime | exact numeral pop frame |
| Countdown end | riser (0.5–1s) | resolves AT ignition |
| Game start | THE HIT (impact + full groove entry) | first movement frame |
| Every object movement | filtered whoosh/slide (short) | quantized to 8th/16th grid |
| False-ending freeze | percussion dip + settle click | freeze frame |
| True freeze | low settle thunk | freeze frame |
| Each badge pop | sparkle/ding, pitch-ascending | 0.1s stagger |
| CTA text slam | low thump + bright top | text pop frame |
| Loop tail | music fade to silence | last 1–1.75s |

### 3.4 Sync rules
1. Quantize EVERYTHING to the musical grid (8th notes at 120 BPM = 0.25s cells; swaps occupy 1 beat or 2 beats).
2. Loudest design moments, in order: IGNITION → CTA slam → badge ripple. The groove itself never drops a chorus.
3. The music's energy curve must rise with the mechanic's difficulty curve — they are the same automation lane.
4. End in silence. The loop restart is the next cold hit.

### 3.5 AI music generation prompts (Suno/Udio or similar)

Use one prompt for the bed, then layer SFX in the editor:

> "Bright playful instrumental electronic groove, 120 BPM, marimba-style plucked synth lead, soft four-on-the-floor kick, tight claps, light 16th-note hi-hats, warm sub-bass, sidechained pads, mobile puzzle game soundtrack feel, cheerful and slightly tense, seamless loop, no vocals, no drops, no melody changes"

Challenge-variant bed:

> "Driving instrumental electronic beat, 125 BPM, minor key, punchy kick, offbeat hats, detuned synth stab lead, subtle vocal-chop texture (no words), competitive video game energy, builds tension without a drop, seamless loop, no vocals"

SFX pack list to source/generate (search terms): `whoosh short`, `UI pop`, `sparkle ding`, `riser 1s`, `impact hit`, `clock tick`, `bass thunk`, `object slide plastic`. Keep every SFX under 0.4s except the riser.

---

## PART 4 — VISUAL DESIGN SPEC

### 4.1 Rendering style
- Clean glossy 3D (Blender / Cinema 4D / game-engine look). "Hyper-casual mobile game" aesthetic.
- Materials: matte-plastic objects with soft specular highlights; soft ambient occlusion contact shadows; even high-key "toy commercial" lighting.
- No film grain, no vignette (except the moody opening shot), no photorealism.

### 4.2 Palette rules (the 4-role system)
Assign exactly four roles; the trackable object must be the highest-contrast element in every frame:

| Role | Specimens' choices |
|---|---|
| Background | teal/mint gradient · purple gradient · amber/brown gradient |
| Objects (cups) | orange · red · golden yellow |
| Trackable (ball) | red · yellow · glowing white |
| Accent (text/UI) | yellow-gold + black · white + black · blue + red |

Rule: background and objects are complementary-adjacent (teal/orange, purple/red, amber/gold) so cups pop; the ball is a third hue nothing else uses; accent colors are reserved for text and UI pills only.

### 4.3 Layout & safe zones (720×1280 reference)
- Title slot: centered, y 12–15%
- Challenge stack: y 15–28%
- Countdown: y 72–78%
- Mid-rolls: y ~75%
- CTA stack: y 80–95%
- Watermark: bottom-center, y ~91%
- Keep the right 15% clear (action rail) and the bottom 12% clear (caption overlay) on uploads; for YouTube Shorts, keep bottom 15% clear (title/end-screen zone).

### 4.4 Camera rules
1. Exactly one camera move: the opening macro→wide pull-back (0.8–1.3s, ease-out).
2. After that: locked, centered, high-angle (30–40° tilt for board games).
3. Never shake, never pan during the mechanic. Motion belongs to objects. A moving camera makes failure feel unfair; a locked camera makes it feel like the viewer's fault (this drives comments).

---

## PART 5 — ANIMATION SPEC

### 5.1 Movement mechanics
- Swap cycle: **lift (~15% height) → slide (straight or curved path) → reseat**. 0.6–0.9s per swap in easy phases; 0.25–0.4s at peak chaos.
- Easing: smooth ease-in-out with slight overshoot on landing + tiny squash on reseat (readable = satisfying). Snappier short eases for challenge episodes.
- Simultaneity ramp: 1 object moving (start) → 2–5 moving at once (peak).
- Path crossing: objects MUST cross/occlude each other mid-video — this is the difficulty core.
- Motion-blur ghost trails: ON during peak phase (translucent after-images smear identity).

### 5.2 The difficulty dial (tune per episode)
Lever order (cheapest → strongest): grid size → swap speed → simultaneity → path crossing → blur trails → decoy beacon.
Target: viewer ~60–80% confident, ~40–60% correct. Too easy = no comments; too hard = exits. A/B: 3×3 = "everyone plays", 4×4 = "everyone argues".

### 5.3 Pacing curve (mandatory shape)
```
readable → escalate → PEAK CHAOS (60-75% mark) → decelerate → FREEZE
```
Never monotone. The deceleration before the freeze is what makes the freeze land.

### 5.4 Reveal choreography
1. Freeze: 0.3–0.5s total stillness (longest still moment in the video).
2. Badges: numbered circles ripple on, 0.1s stagger, overshoot pop, ascending-pitch dings.
3. Optional decoy: one badge glows/highlights (ambiguity = comment fuel).

---

## PART 6 — HOOK LIBRARY (on-screen command cards)

This format's hooks are 2–6 word imperatives/dares that assign the viewer a task. Verified specimens: `KEEP YOUR EYES ON IT` · `EVERY CUP MOVES` · `CAN YOU KEEP UP FOR 15 SECONDS?` (+ `LEVEL: IMPOSSIBLE` · `WATCH THIS BALL`).

### 6.1 The 8 hook formulas of the interactive-challenge format

| # | Formula | Template | Specimen / example |
|---|---|---|---|
| H1 | Gaze Command | `{VERB} YOUR EYES ON {object}` | KEEP YOUR EYES ON IT |
| H2 | Total-Movement Threat | EVERY {object} MOVES | EVERY CUP MOVES |
| H3 | Capability Dare | CAN YOU {skill} FOR {N} SECONDS? | CAN YOU KEEP UP FOR 15 SECONDS? |
| H4 | Difficulty Prime | LEVEL: {IMPOSSIBLE/EXTREME/INSANE} + ●●●●● meter | LEVEL: IMPOSSIBLE |
| H5 | Point Directive | WATCH THIS {object} + 3D arrow | WATCH THIS BALL |
| H6 | Countdown Contract | {N} SECONDS. NO BLINKING. | 15 SECONDS. DON'T BLINK. |
| H7 | Population Challenge | 99% FAIL THIS | (classic variant — use honestly) |
| H8 | Series Badge | {SERIES NAME} #{N} | FOCUS TEST #7 |

Rules:
- The hook card is on screen at frame 1.00 — before the reveal completes.
- Pair a Gaze Command (H1/H5) with the hero shot; pair a Dare (H3/H4) with the challenge stack.
- One hook voice per episode: either command ("watch this") or dare ("can you"), not both. (Specimens: 83239/36590 = command+series; 97233 = dare stack.)
- Numbers over adjectives: "15 SECONDS", "16 CUPS", "LEVEL 9".

### 6.2 Scoring a hook (adapted from instagram-agent-skill `hookscore.py` properties)
Score each candidate hook 0–2 on five properties, keep 7+ of 10:
- **LENGTH** — readable in ≤1s (≤6 words)?
- **SPECIFICITY** — contains a number or named object?
- **STAKES** — implies loss/failure (fail, lose, impossible, don't)?
- **FRONTLOAD** — the interesting word in the first 2 words?
- **ADDRESS** — aimed at ONE viewer ("YOU")?

### 6.3 Mid-roll re-hook formulas (for challenge episodes, at ~6s and ~11s)
`STILL WITH ME?` · `DON'T LOOK AWAY` · `NOT YET…` · `HERE IT COMES` · `FASTER NOW` — pop in/out in ≤0.6s with an accent stab. Place at the 33%/66% retention sag points.

---

## PART 7 — TEXT CARD SPEC

- One display family: heavy rounded/condensed all-caps (Luckiest Guy, Bangers, Archivo Black).
- Always: color fill + thick black stroke + soft drop shadow. Fill palette: white, yellow-gold, one brand accent (blue).
- Cards POP (scale-bounce ~110% overshoot → settle). Never fade.
- Max 6 words per card; challenge stack max 4 cards.
- Persistent cards (title) hold 15+ seconds; command cards hold 1–1.2s; mid-rolls ≤0.6s.
- The title slot performs a hard swap to the follow CTA at the end (same position = no layout change).

---

## PART 8 — CTA & SERIALIZATION SPEC

### 8.1 The CTA stack (bottom, in order)
```
WHICH {OBJECT}?                      ← the question (white)
COMMENT YOUR {NUMBER/ANSWER}         ← the command (white, in dark pill w/ yellow border)
ANSWER IN THE NEXT {SERIES} EPISODE  ← the open loop (yellow, same pill)
FOLLOW FOR MORE                      ← title-slot swap at end (optional)
```
Rules: one question + one comment command + one loop line. Comment friction must be a single digit (numbered badges guarantee this). If the episode is a pure comment-optimization test, drop the follow CTA (specimen 97233 did exactly this).

### 8.2 Serialization rules
1. Number every episode (#7, #9…) in the title card.
2. The answer to episode N is only available in episode N+1 (or a pinned comment after 24–48h — decide per account strategy).
3. Keep a fixed watermark (logo + handle) bottom-center from ~3.5s.
4. Freeze everything else: structure, sound family, typography. Change only 1–2 variables per episode (grid size, palette, hook style, CTA load) so the account's analytics stay readable as an A/B log.

---

## PART 9 — AI PRODUCTION PIPELINE (step-by-step for an LLM agent)

### Step 1 — Concept (5 minutes)
1. Pick the mechanic: trackable object + containers (ball/cups, coin/shells, fish/bubbles, bee/flowers, emoji/tiles…).
2. Pick difficulty: grid size + dial (Part 5.2).
3. Pick episode type: **standard** (series title + command hook + follow CTA) or **challenge** (dare stack + mid-rolls + comment-only CTA).
4. Write the beat sheet (Part 2 template) with exact timings.

### Step 2 — Text pass
1. Write 3 hook candidates (different formulas), score them (Part 6.2), pick the winner.
2. Write the full card list: hook card → title → countdown → mid-rolls → question → CTA pill → loop line. Verbatim, ≤6 words each.
3. Check: nothing above y=230 or below y=1440 on a 1080×1920 export; right 230px clear.

### Step 3 — Visuals (pick one track)

**Track A — Procedural 3D (exact-match, what the specimens use):**
- Generate a Blender scene via script: grid of cups (geometry nodes or array), one ball, a seeded shuffle animation (python: random swap sequence with lift/slide/settle keyframes, ease-in-out + overshoot), motion blur on, locked camera, one opening dolly-out. Text cards rendered as textured planes or composited later.
- Prompt for the code-generating LLM:
> "Write a Blender 4.x Python script: a 4x4 grid of glossy orange cups on a teal gradient background, one red glossy ball under cup (row 2, col 1). Animate a seeded random shuffle: 24 swaps over 12 seconds, each swap = lift 0.15× cup height, slide along a straight path, reseat with slight overshoot; swap duration ramps from 0.9s to 0.3s; 2–4 simultaneous swaps in the middle third; motion blur enabled; camera locked orthographic-ish 35° high angle; then a 0.4s freeze, then circular numbered badges 1–16 pop onto cups with 0.1s stagger. Render 720×1280 30fps, 18s."

**Track B — AI video generators (Veo / Sora / Runway / Kling / Pika):**
- Generate the board + shuffle in 2–4 stitched clips with a consistent-style prompt, then fix timing in the editor. Template:
> "Vertical 9:16 clean 3D render, mobile-game aesthetic: a 4×4 grid of glossy golden cups on a warm amber gradient background, a glowing white ball revealed under the center cup at macro close-up, camera pulls back to show the full board, then cups rapidly shuffle positions — smooth, playful, evenly lit, soft shadows, saturated colors, no text, 30fps"
- Then in the editor: cut to the beat grid, add text cards, badges, SFX.
- Caveat: AI video gives less control over swap choreography — best for hero shots and background loops; combine with Track A or C for the mechanic.

**Track C — Manual editor (CapCut/Premiere/After Effects):**
- Stock 3D assets or a simple 2D motion-graphics version (cups as sprites). Keyframe values: lift = +15% height over 0.15s, slide 0.3–0.6s ease-in-out, overshoot 8%, squash 5% on landing.

### Step 4 — Audio
1. Generate/select the bed (Part 3.5 prompts), 110–128 BPM.
2. Lay the 5-phase architecture: silence the bed from 0.5–3.0s (keep ticks), ignition hit at ~3.3s, ride the groove, peak + fade from the CTA to the last frame.
3. Place the SFX map (Part 3.3) — every visual event gets its sound, quantized to the grid.

### Step 5 — Assembly checklist
- [ ] Frame 1: hook card + hero object + full-level audio (triple stimulus)
- [ ] One camera move only, then locked
- [ ] Countdown in near-silence; ignition = loudest moment
- [ ] Escalation curve with 2–3 false endings (standard) or mid-roll re-hooks (challenge)
- [ ] Freeze → badge ripple → CTA stack
- [ ] Fade to silence at the last frame; frame N visually rhymes with frame 1
- [ ] Watermark from ~3.5s
- [ ] Export 9:16, 30fps, 15–20s

### Step 6 — QC scorecard (reject the video if any FAIL)
| Check | Pass condition |
|---|---|
| 0.5s test | Pausing at 0.5s shows: object + hook text + motion/light |
| Silence test | Mute the video — the full story is still readable (text carries it) |
| Ignition test | Waveform shows the loudest spike at the game-start moment |
| Friction test | The answer can be given in one digit/word |
| Loop test | Playing end→start feels intentional (fade to silence, visual rhyme) |
| CTA test | Exactly one question, one comment command, one loop line |
| Honesty test | No fabricated metrics, no fake "99% fail" unless true/verifiable |

---

## PART 10 — GENERALIZING BEYOND CUP GAMES

The format is: **assign a tracking/judgment task → make it escalate → freeze → ask for a one-token answer → defer the solution.** Any content that fits that spine works. Verified-style variants by niche:

| Niche | Mechanic | Question | Answer token |
|---|---|---|---|
| Puzzle/attention | ball under cups | WHICH CUP? | number |
| Math/brain | count moving objects, spot the odd one | HOW MANY? | number |
| Language | find the misspelled word in a moving list | WHICH WORD? | the word |
| Driving/test prep | which sign breaks the rule in an animated intersection | WHICH ONE? | number |
| Fitness | count the reps the avatar actually completes | HOW MANY REPS? | number |
| Design/UI | spot the inconsistent icon in an animating grid | WHICH ICON? | position |
| Finance edu | follow the money through animated accounts | WHERE DID IT GO? | account name |
| Memory | 5 objects shown, one swaps after a flash | WHAT CHANGED? | object name |

Same beat sheet, same audio architecture, same CTA stack. Swap the skin, keep the spine.

---

## PART 11 — WORKED EXAMPLE (LLM: generate this on demand)

Request: *"make a focus test about a bee among flowers"*

```
EPISODE: FOCUS TEST #12 — "FIND THE BEE"
LENGTH: 17.5s | MECHANIC: one bee lands on 1 of 16 flowers (4x4), flowers then swap
DIFFICULTY: standard (4x4, blur trails on, no decoy)
PALETTE: bg = soft sky-blue gradient | flowers = pink/red mix | bee = yellow-black
         accent = yellow-gold text

t=0.00  HOOK: "KEEP YOUR EYES ON IT" (yellow caps, black stroke) + macro bee on a
        flower petal, glowing ring, one petal lifting away — shimmer SFX + stab
t=1.10  PULL-BACK → full 4x4 flower grid on sky gradient — downbeat on reveal
t=1.70  COUNTDOWN 3 (tick) — music → near-silence
t=2.50  COUNTDOWN 2 (tick)
t=3.30  COUNTDOWN 1 (tick) → IGNITION: flowers begin swapping (strongest hit + riser)
t=3.30  ESCALATION: 0.9s/swap → 0.3s/swap by t=10.5; 2-4 simultaneous; petals cross;
        motion-blur ghost trails from t=8
t=14.30 DECELERATION → TRUE FREEZE at t=14.90 (0.4s, settle thunk)
t=15.10 BADGE RIPPLE 1..16 (0.1s stagger, ascending dings)
t=16.10 CTA SLAM: WHICH FLOWER? / COMMENT YOUR NUMBER / ANSWER IN THE NEXT FOCUS TEST
t=16.90 FADE TO SILENCE
```

Visual prompt (Veo/Runway): *"Vertical 9:16 clean 3D render, mobile-game style: macro shot of a cute glossy yellow-black bee on a pink flower petal with a soft glowing ring around it, petals lift to reveal it, camera pulls back to a 4x4 grid of glossy pink and red flowers on a soft sky-blue gradient, flowers then swap positions rapidly in overlapping paths, playful even lighting, saturated, no text"*
Music prompt (Suno): Part 3.5 standard bed prompt.
SFX map: shimmer (bee reveal) · pop-pop (grid) · ticks (countdown) · riser → hit (ignition) · soft whoosh per flower swap · thunk (freeze) · ding ripple (badges) · thump+top (CTA).

---

## PART 12 — INTEGRATION WITH instagram-agent-skill

If operating inside the `Jakeschincariol/instagram-agent-skill` ecosystem:

- **Hooks:** this format's cards (Part 6) are on-screen hooks, not spoken hooks. Write them separately per the repo's rule ("on screen is the shorter, blunter one"). Map: H3 Capability Dare ≈ repo #18 Cold Open Demo / #10 If This Then Watch; H4 Difficulty Prime ≈ repo #23 The Statistic's specificity rule; H8 Series Badge is format-specific.
- **Scoring:** run card candidates through `hookscore.py`'s five properties (LENGTH, SPECIFICITY, STAKES, FRONTLOAD, ADDRESS) — Part 6.2 mirrors them.
- **Timing:** `beats.py` flags hooks past 3s and beats over 4s. This format complies by design: hook card at 0.00s, ignition at 3.3s, no static frame longer than ~1s anywhere.
- **Voice:** the repo's voice profile does not apply (no spoken words) — the account's "voice" is the visual/sound identity; document it in `~/.claude/instagram/voice.md` as a brand sheet instead.
- **Captions:** after render, write the caption with the question repeated + 3–5 hashtags; first 125 chars must contain the question (visible-in-feed rule).
- **Publishing:** the repo's rule stands — the LLM produces the package; a human reviews and posts.

---

## QUICK REFERENCE CARD (paste into any LLM system prompt)

```
FORMAT: 9:16, 30fps, 15-20s, NO narration. Music+SFX+text only.
SPINE:  HERO SHOT(0-1.2) → PULL-BACK(→2) → COUNTDOWN in silence(→3.3) →
        IGNITION = loudest hit(3.3) → ESCALATION WAVES(→14) → FREEZE(15) →
        BADGE RIPPLE(15.5) → CTA STACK(16.5) → FADE TO SILENCE.
HOOK:   imperative or dare, ≤6 words, on screen at frame 1, with a number.
AUDIO:  instant start → 1.3s near-silence → strongest hit → climbing groove
        (whoosh per movement) → peak at CTA → fade. 110-128 BPM.
RULES:  locked camera after opening zoom | every movement has an SFX |
        answer = one digit | never reveal the answer | end in silence |
        watermark from 3.5s | change only 1-2 variables per episode.
```

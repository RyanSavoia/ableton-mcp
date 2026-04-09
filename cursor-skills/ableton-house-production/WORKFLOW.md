# Reference-Driven House Production Workflow

## System Overview

This replaces the old "tutorial rules → single guess → iterate" approach.
The new loop: **Reference → Candidates → Human Picks → Refine Winners**.

---

## Phase 0: Session Setup

Before making any music:
1. Human provides 1-2 **reference tracks** (artist + track name, or audio file)
2. Human states the **section goal** (e.g. "bass drop", "intro groove", "breakdown")
3. Human states the **target lane** (e.g. "Fisher dark roller", "Chris Lake acid", "Dom Dolla funky")

If reference audio is available, analyze with `audio-analysis` MCP:
- BPM, key
- Bass register (what octave is the bass in?)
- Pattern density (sparse vs rolling)
- Rhythmic character (straight vs swung, offbeat vs on-beat)

If no audio (just track name), use known genre conventions for the target lane.

---

## Phase 1: Preset Selection

From `preset-library.json`, select 4-6 presets that match the target lane.
**Each candidate gets a DIFFERENT preset.** Sound and pattern are paired, never separated.

Priority order for preset selection:
1. **Validated presets** with matching lane tags (human has heard and approved these)
2. **Unvalidated presets** with matching vibe tags (need audition)
3. **Wildcard** — one preset from outside the expected lane for surprise

---

## Phase 2: Candidate Generation

Generate **4-6 groove candidates** in distinct archetypes.

### The 5 Core Archetypes

| Archetype | Character | Pattern style | Typical preset type |
|-----------|-----------|---------------|-------------------|
| **Minimal Roller** | Hypnotic, one-note pulse | Offbeat 8ths, max 2 pitch changes per 4 bars, rely on sidechain pump | Warm/round |
| **Plucky Pocket** | Tight, bouncy, gaps matter | Short notes (0.2-0.3), strategic gaps, some on-beat notes | FM/pluck |
| **Octave-Tension** | Dramatic, energetic | Root-heavy with octave stabs, escalating intensity | Gritty/aggressive |
| **Dark Low-Register** | Heavy, ominous, sparse | Fewer notes, longer durations, flat-7th and minor intervals | Dark/growl |
| **Acid/Knock Groove** | Squelchy, percussive | Slides, resonance, 303-style movement | Acid/303 |

### Candidate Rules
- Each candidate occupies its own **clip slot** on the bass track
- Each clip is **named** with its archetype (e.g. "A-Roller", "B-Pocket")
- All candidates are **level-matched** (same track volume)
- All candidates share the **same sidechain setup**
- Candidates should be **2-4 bars**, looping

### Pattern Generation Guidelines
- Pattern and preset are ONE decision, not two
- The pattern should exploit what the preset does well
- If the preset has filter envelope, use velocity variation
- If the preset has glide, use legato/slides
- If the preset is plucky, use shorter notes with gaps
- If the preset is sustained, use longer notes with fewer gaps

---

## Phase 3: Human Fast Audition

### Audition Protocol
1. Fire drums (always playing as reference)
2. Fire candidate A → human listens 10-15 seconds
3. Human says: **"next"** (move on), **"yes"** (winner), or **"no"** (eliminate)
4. Fire candidate B → repeat
5. Continue through all candidates
6. Human picks **top 1-2 winners**

### Audition Rules
- NEVER explain the pattern while auditioning — let the sound speak
- NEVER ask "how was that?" — wait for human to speak first
- Keep transitions fast — the human's attention is the bottleneck
- If human says "next" on everything, acknowledge the round failed and ask what was closest/furthest

### After Audition
- **If 1-2 winners**: proceed to Phase 4 (Refinement)
- **If no winners but "closest"**: generate 4 new variations branching from the closest
- **If total rejection**: change the reference or target lane — the archetype set was wrong

---

## Phase 4: Refine Winners

Take the winning candidate(s) and make targeted improvements:

### Sound refinements
- Adjust filter cutoff/resonance
- Add/modify saturation
- EQ shaping
- Adjust sidechain depth/release

### Pattern refinements
- Lengthen to 4-8 bars with variation in bars 3-4
- Adjust note durations (tighter/looser)
- Adjust velocity curve
- Add/remove one note to change groove feel
- Apply groove template (swing)

### Refinement Rules
- Make ONE change at a time
- Play after each change
- Human confirms or rejects each change
- Never make 5 changes then play — that makes it impossible to know what helped

---

## Phase 5: Lock and Layer

Once bass groove is locked:
1. **Lock the clip** (don't touch it again)
2. **Move to next element**: sub bass, texture layer, chords, or arrangement
3. Repeat Phases 1-4 for each new element
4. Each new element is generated IN CONTEXT — drums + locked bass always playing

---

## Tool Priority List

### Tier 1: Immediate (current setup, no new tools)
| Improvement | How |
|-------------|-----|
| Preset library | Browser search + human audition tagging |
| Multi-candidate workflow | Multiple clip slots, fast fire/swap |
| Archetype diversity | Pair different presets with different patterns |
| Fast audition loop | Fire clips in sequence, human picks |
| Level matching | Set all candidates to same track volume |

### Tier 2: Near-term (add Metric AB + Youlean)
| Improvement | How |
|-------------|-----|
| Loudness-matched A/B | Metric AB compares candidate to reference at matched loudness |
| Consistent metering | Youlean ensures all candidates hit same LUFS |
| Reference comparison | Load reference into Metric AB, compare bass energy/spectrum |

### Tier 3: Later (NeuralNote + RipX)
| Improvement | How |
|-------------|-----|
| Reference MIDI extraction | NeuralNote converts reference bass audio → MIDI notes |
| Stem isolation | RipX separates bass from reference track |
| Pattern cloning | Use extracted MIDI as starting point, then mutate |
| Sound matching | Compare AI bass to isolated reference bass spectrum |

### Tier 3 is the game-changer
Once we can extract MIDI from reference tracks, we go from "guess what good patterns sound like" to "start from a known-good pattern and mutate." This eliminates the fundamental blind-taste problem.

---

## Anti-Patterns (things to NEVER do again)

1. **Never generate a single "best guess" candidate.** Always 4-6 options.
2. **Never separate sound selection from pattern writing.** They are one decision.
3. **Never iterate on a pattern the human said is bad.** Generate fresh candidates instead.
4. **Never explain theory instead of producing options.** The human wants music, not education.
5. **Never spend more than 2 rounds on one element.** If 2 rounds of candidates fail, change the reference or target lane.
6. **Never tweak a raw oscillator when a preset exists.** Presets are made by people who can hear.

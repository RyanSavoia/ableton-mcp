# Operator Deep Knowledge — Learned from Ableton Manual + MIDI Spec

## MIDI Note to Frequency (A4=440Hz standard)

Formula: f = 440 × 2^((n-69)/12)

### Sub-bass range notes I will actually use (Ableton convention: C3 = MIDI 60 = middle C):
| MIDI | Ableton Name | Frequency | Use |
|------|-------------|-----------|-----|
| 36 | C1 | 65.41 Hz | Bass root |
| 37 | C#1/Db1 | 69.30 Hz | Bass root (Db minor key) |
| 38 | D1 | 73.42 Hz | |
| 39 | Eb1 | 77.78 Hz | Minor 3rd of C |
| 40 | E1 | 82.41 Hz | Minor 3rd of Db |
| 41 | F1 | 87.31 Hz | 4th of C |
| 42 | F#1 | 92.50 Hz | 4th of Db |
| 43 | G1 | 98.00 Hz | 5th of C |
| 44 | Ab1 | 103.83 Hz | 5th of Db |
| 45 | A1 | 110.00 Hz | |
| 46 | Bb1 | 116.54 Hz | |
| 47 | B1 | 123.47 Hz | |
| 48 | C2 | 130.81 Hz | Upper bass range |

Sub-bass = 20-80Hz. Bass = 80-250Hz.
For house sub bass: C1-G1 (MIDI 36-43) = 65-98Hz in Ableton notation. This is the sweet spot.

NOTE ON NAMING: Ableton uses C3 = MIDI 60 (middle C). The MIDI spec table from
inspiredacoustics.com uses C4 = MIDI 60. When I say "C1" I mean Ableton's C1 = MIDI 36.

### Key insight about Operator's Coarse parameter:
Operator's "Coarse" follows the HARMONIC SERIES, not semitones or octaves.
- Coarse 0 = OFF (no output from this oscillator's harmonic)
- Coarse 0.5 = half the frequency (one octave below)
- Coarse 1 = fundamental (same pitch as played note)
- Coarse 2 = 2nd harmonic (one octave above)
- Coarse 3 = 3rd harmonic (octave + fifth above)
- Coarse 4 = 4th harmonic (two octaves above)

**CRITICAL: Coarse 1 does NOT mean "1 semitone up." It means "1x the fundamental frequency" = same pitch as the MIDI note.**
Coarse 0.5 = one octave DOWN from played note.

So with Coarse=1 and no transpose, MIDI 37 plays at 69.3Hz (C#1 in Ableton). That IS the sub range.
With Transpose=-24 and Coarse=1, MIDI 37 plays at 69.3/4 = 17.3Hz — INAUDIBLE.
With Transpose=-24 and Coarse=1, MIDI 61 plays at 277.18/4 = 69.3Hz — correct but unnecessarily complex.

**SIMPLEST APPROACH: Transpose=0, Coarse=1, play notes at MIDI 36-43 (C1-G1 in Ableton). Done.**

## Operator's Algorithm System

11 algorithms. Algorithm number = index starting at 0.
- Algorithm 0 (Alg 1): All four oscillators output directly to audio. NO FM modulation. 
  This is ADDITIVE synthesis — just layers of sound stacked up.
- Other algorithms: Oscillators feed into each other for FM synthesis.

**For pure sub bass: Algorithm 0 is correct.** Only one oscillator making sound, no FM complexity.

## ADSR Envelope — How It Actually Works

The envelope has these stages:
1. ATTACK: Note-on triggers. Sound rises from Initial Level to Peak Level over Attack time.
2. DECAY: Sound falls from Peak Level to Sustain Level over Decay time.  
3. SUSTAIN: Sound stays at Sustain Level AS LONG AS THE NOTE IS HELD.
4. RELEASE: Note-off triggers. Sound falls from Sustain Level to zero over Release time.

**THE CRITICAL INSIGHT I KEPT MISSING:**
"Sustain" is a LEVEL, not a time. It's the volume the note holds at while the key is down.
But the note must be HELD DOWN (MIDI note must still be ON) to stay in sustain.

If note duration < Attack + Decay time → note-off fires during decay → skips straight to Release.
The note never reaches sustain phase. It just attacks, partially decays, then releases.

**THIS IS WHY SHORT NOTES SOUND PLUCKY:**
At 126 BPM, 1 beat = 0.476 seconds.
- Duration 0.5 beats = 0.238 seconds = 238ms
- Duration 0.9 beats = 0.428 seconds = 428ms
- Duration 0.95 beats = 0.452 seconds

If attack = 0ms and decay = long, a 238ms note will:
- Instantly reach peak, start decaying, then note-off at 238ms triggers release.
- With sustain=1.0 (max), the note stays at max during "sustain" phase, but only for 238ms total including attack. Then release begins.
- Actually with sustain=1.0, decay doesn't matter because it decays TO the sustain level, which is max. So the note stays at full volume for the entire note duration, then releases.

**So with sustain=1.0, note duration directly controls how long the sound is heard at full volume.**
0.5 beats = 238ms of full volume, then release fade.
0.9 beats = 428ms of full volume, then release fade.

For a SUSTAINED boomy bass, I want long notes. 0.9+ beats = good.

## Operator Filter Types (parameter index 166)

| Value | Type |
|-------|------|
| 0 | Lowpass — lets LOW frequencies through, cuts highs |
| 1 | Highpass — lets HIGH frequencies through, CUTS LOWS |
| 2 | Bandpass — lets a band through, cuts both sides |
| 3 | Notch — cuts a band, lets both sides through |
| 4 | Morph — sweepable between types |

**I set this to 1 (HIGHPASS) when I meant 0 (LOWPASS). A highpass filter on a sub bass literally removes the sub frequencies. That was the "broken TV" sound.**

Filter Freq (parameter 170): 0.0-1.0 normalized range.
- 0.0 = minimum frequency (~20Hz)
- 1.0 = maximum frequency (~20kHz)
- For lowpass on sub bass: set high (0.8-1.0) to let everything through, or moderate (0.4-0.6) to cut some highs

**For a pure sine sub bass, the filter should just be fully open (freq=1.0) or turned off entirely.** A sine wave has no harmonics to filter anyway.

## Operator Volume (parameter index 4)
Range 0.0-1.0. This is the global output volume of the entire instrument.
0.85 ≈ 0dB (unity gain in Ableton's convention).

## What I Should Actually Do For Sub Bass

1. Load raw Operator (no preset)
2. Algorithm 0 (additive, already default)
3. Only Osc A on (B, C, D off — already default for levels, but explicitly turn them off)
4. Osc-A Wave = 0 (Sine — already default)
5. A Coarse = 1 (fundamental — already default... I NOW KNOW this means "1x frequency" not "+1 semitone")
6. Transpose = 0 (no transposition needed)
7. Ae Sustain = 1.0 (max sustain level — already default)
8. Ae Attack = tiny (0.01-0.02, avoids click)
9. Ae Release = moderate (0.3-0.5, smooth tail)
10. Filter: either OFF or Lowpass with Freq=1.0 (wide open). NEVER highpass.
11. Tone = 0 (darkest)
12. Volume = 0.85
13. Play notes at MIDI 37 (C#1 in Ableton = 69.3Hz) for root in Db minor
14. Note duration = 0.9 beats minimum for sustained boom
15. Spread = 0 (mono)
16. Glide on for smooth note transitions

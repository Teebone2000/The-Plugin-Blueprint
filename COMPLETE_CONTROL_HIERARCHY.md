# DIGITAL CAPERS PLUGIN - COMPLETE CONTROL HIERARCHY

## LAYOUT OVERVIEW
```
┌─────────────────────────────────────────────────────────────────────────────┐
│ GLOBAL HEADER: Logo | Preset Dropdown | A/B | Undo/Redo | Δ | Compensate  │
│                                                        Hard Bypass          │
├────────┬──────────┬──────────┬──────────┬──────────┬──────────┬──────────┐
│ INPUT  │COMPRESSOR│SATURATION│ LIMITER  │  MASTER  │ CLIPPER  │          │
│        │          │ (4-BAND) │          │          │          │          │
└────────┴──────────┴──────────┴──────────┴──────────┴──────────┴──────────┘
```

---

## GLOBAL HEADER CONTROLS

### Top-Left Corner
**LOGO**: "DIGITAL CAPERS" text (non-interactive)

### Center Controls
**PRESET DROPDOWN**
- Type: Dropdown selector
- Options: 25 presets (Default, Vocal Master, Drum Bus, Mix Bus Glue, Bass Enhancement, etc.)
- Default: "Default"
- Function: Loads preset parameter states

**A/B BUTTON**
- Type: Toggle button
- States: A | B
- Default: A
- Color: Electric blue when B is active
- Function: Switches between two parameter state snapshots for comparison

**UNDO BUTTON** (← arrow)
- Type: Momentary button
- Color: Flashes white briefly when clicked
- Function: Undoes last parameter change

**REDO BUTTON** (→ arrow)
- Type: Momentary button
- Color: Flashes white briefly when clicked
- Function: Redoes previously undone parameter change

### Top-Right Corner
**Δ (DELTA) BUTTON**
- Type: Toggle button (global)
- Color when active: RED (#ef4444)
- Default: OFF
- Function: Global delta listen mode - enables hearing the difference between processed and unprocessed signal

**COMPENSATE BUTTON**
- Type: Toggle button
- Color when active: Electric blue (#06b6d4)
- Default: OFF
- Function: Automatic gain compensation to maintain perceived loudness when processing is engaged

### Bottom-Right Corner
**HARD BYPASS BUTTON**
- Type: Momentary button
- Color: Flashes electric blue briefly
- Default: OFF
- Special behavior: When pressed, all "ON" buttons flash red and display "X" instead of their normal label
- Function: Instantly bypasses all processing

---

## 1. INPUT PANEL (Left-most)

### Meters
**INPUT METER (L/R)**
- Type: Dual vertical LED meters
- Range: -∞ to 0 dB
- Colors: Dark electric blue (low) → Bright electric blue (mid) → Red (peak)

### Knobs
**TRIM KNOB**
- Range: -12 dB to +12 dB
- Default: 0 dB
- Function: Input gain adjustment

**LO-PASS KNOB**
- Range: 1 kHz to 20 kHz
- Default: 20 kHz
- Function: Low-pass filter frequency

**HI-PASS KNOB**
- Range: 20 Hz to 500 Hz
- Default: 20 Hz
- Function: High-pass filter frequency

**VOICE KNOB**
- Range: -50 to +50 (laid-back ↔ forward)
- Default: 0
- Function: Tonal tilt/character adjustment

**VOICE BIAS KNOB**
- Range: -50 to +50
- Default: 0
- Function: Harmonic emphasis following voice tilt direction

### Buttons
**MONO BUTTON**
- Type: Toggle button
- Color when active: Electric blue
- Default: OFF
- Function: Sums stereo input to mono

**Ø (POLARITY) BUTTON**
- Type: Toggle button
- Color when active: Electric blue
- Default: OFF
- Function: Inverts polarity/phase of input signal

**Δ (DELTA) BUTTON**
- Type: Toggle button
- Color when active: RED (#ef4444)
- Default: OFF
- Function: Input-specific delta listen mode

**COMPENSATE BUTTON**
- Type: Toggle button
- Color when active: Electric blue
- Default: OFF
- Function: Input-specific gain compensation

---

## 2. COMPRESSOR PANEL

### Visual Display
**COMPRESSION WAVEFORM DISPLAY**
- Type: Visual representation showing compression curve and gain reduction
- Updates in real-time based on threshold, ratio, attack, and release

### Meters
**GR METER (Gain Reduction)**
- Type: Horizontal LED meter
- Range: 0 to -20 dB
- Colors: Dark electric blue → Bright electric blue → Red (heavy compression)

### Knobs
**S/C HPF KNOB** (Sidechain High-Pass Filter)
- Range: 20 Hz to 500 Hz
- Default: 90 Hz
- Function: High-pass filter applied to detection circuit (sidechain)

**THRESH KNOB** (Threshold)
- Range: -40 dB to 0 dB
- Default: -19.4 dB
- Function: Level at which compression begins

**RATIO KNOB**
- Range: 1:1 to 20:1
- Default: 1.81:1
- Function: Compression ratio

**ATTACK KNOB**
- Range: 0.1 ms to 100 ms
- Default: 6.3 ms
- Function: Time for compressor to react to signal above threshold

**RELEASE KNOB**
- Range: 10 ms to 1000 ms
- Default: 163.7 ms
- Function: Time for compressor to return to normal after signal drops below threshold

**MAKEUP KNOB**
- Range: -12 dB to +12 dB
- Default: 0 dB
- Function: Gain added after compression

### Faders
**STEREO LINK FADER**
- Range: 0% to 100%
- Default: 100%
- Function: Amount of stereo linking (0% = dual-mono, 100% = fully linked)

### Multi-State Buttons
**M/S MODE BUTTON**
- Type: Cycle button
- States: STEREO → MID → SIDE → M>S → S>M → (back to STEREO)
- Default: STEREO
- Color: Electric blue when not on STEREO
- Function: Mid/Side processing mode

**TYPE BUTTON**
- Type: Cycle button
- States: CLASSIC → MODERN → VINTAGE → (back to CLASSIC)
- Default: CLASSIC
- Color: Electric blue when not on CLASSIC
- Function: Compression algorithm character

### Toggle Buttons
**ON BUTTON**
- Type: Toggle button
- Color when active: Electric blue
- Default: ON
- Special behavior: Shows "X" in red during Hard Bypass
- Function: Enables/disables compressor

**SOLO BUTTON**
- Type: Toggle button
- Color when active: Electric blue
- Default: OFF
- Function: Solo only compressor output (mute other sections)

**Δ (DELTA) BUTTON**
- Type: Toggle button
- Color when active: RED (#ef4444)
- Default: OFF
- Function: Compressor-specific delta listen mode

---

## 3. SATURATION PANEL (4-Band Multiband Saturation)

### Global Saturation Controls
**SAT MIX KNOB**
- Range: 0% to 100%
- Default: 100%
- Function: Dry/wet mix for entire saturation section

**SAT ON BUTTON**
- Type: Toggle button
- Color when active: Electric blue
- Default: ON
- Special behavior: Shows "X" in red during Hard Bypass
- Function: Master on/off for saturation section

**SAT SOLO BUTTON**
- Type: Toggle button
- Color when active: Electric blue
- Default: OFF
- Function: Solo only saturation output

**SAT Δ (DELTA) BUTTON**
- Type: Toggle button
- Color when active: RED (#ef4444)
- Default: OFF
- Function: Saturation section delta listen mode

### Crossover Split Points
**LOW SPLIT KNOB**
- Range: 50 Hz to 1 kHz
- Default: 250 Hz
- Function: Frequency dividing LOW and LO-MID bands

**MID SPLIT KNOB**
- Range: 500 Hz to 5 kHz
- Default: 2000 Hz
- Function: Frequency dividing LO-MID and HI-MID bands

**HIGH SPLIT KNOB**
- Range: 2 kHz to 16 kHz
- Default: 8000 Hz
- Function: Frequency dividing HI-MID and HIGH bands

---

### BAND 1: LOW (Sub-bass / Bass)

**LOW ON BUTTON**
- Type: Toggle button
- Color when active: Electric blue
- Default: ON
- Function: Enable/disable LOW band processing

**LOW SOLO BUTTON**
- Type: Toggle button
- Color when active: Electric blue
- Default: OFF
- Function: Solo only LOW band

**LOW Δ (DELTA) BUTTON**
- Type: Toggle button
- Color when active: RED (#ef4444)
- Default: OFF
- Function: LOW band delta listen

**LOW DRIVE KNOB**
- Range: 0 to 100
- Default: 22.9
- Function: Saturation amount for LOW band

**LOW MIX KNOB**
- Range: 0% to 100%
- Default: 100%
- Function: Dry/wet mix for LOW band

**LOW M/S FOCUS FADER**
- Range: -100 (Side) to 0 (Stereo) to +100 (Mid)
- Default: 0
- Function: Mid/Side emphasis for LOW band saturation

**LOW ALGORITHM BUTTON**
- Type: Cycle button
- States: TUBE → TAPE → SOLID-STATE → TRANSFORMER → (back to TUBE)
- Default: TUBE
- Color: Electric blue when active algorithm displayed
- Function: Saturation algorithm type for LOW band

---

### BAND 2: LO-MID (Low-mids)

**LO-MID ON BUTTON**
- Type: Toggle button
- Color when active: Electric blue
- Default: ON
- Function: Enable/disable LO-MID band processing

**LO-MID SOLO BUTTON**
- Type: Toggle button
- Color when active: Electric blue
- Default: OFF
- Function: Solo only LO-MID band

**LO-MID Δ (DELTA) BUTTON**
- Type: Toggle button
- Color when active: RED (#ef4444)
- Default: OFF
- Function: LO-MID band delta listen

**LO-MID DRIVE KNOB**
- Range: 0 to 100
- Default: 22.0
- Function: Saturation amount for LO-MID band

**LO-MID MIX KNOB**
- Range: 0% to 100%
- Default: 100%
- Function: Dry/wet mix for LO-MID band

**LO-MID M/S FOCUS FADER**
- Range: -100 (Side) to 0 (Stereo) to +100 (Mid)
- Default: 0
- Function: Mid/Side emphasis for LO-MID band saturation

**LO-MID ALGORITHM BUTTON**
- Type: Cycle button
- States: TUBE → TAPE → SOLID-STATE → TRANSFORMER → (back to TUBE)
- Default: TAPE
- Color: Electric blue when active algorithm displayed
- Function: Saturation algorithm type for LO-MID band

---

### BAND 3: HI-MID (Upper-mids)

**HI-MID ON BUTTON**
- Type: Toggle button
- Color when active: Electric blue
- Default: ON
- Function: Enable/disable HI-MID band processing

**HI-MID SOLO BUTTON**
- Type: Toggle button
- Color when active: Electric blue
- Default: OFF
- Function: Solo only HI-MID band

**HI-MID Δ (DELTA) BUTTON**
- Type: Toggle button
- Color when active: RED (#ef4444)
- Default: OFF
- Function: HI-MID band delta listen

**HI-MID DRIVE KNOB**
- Range: 0 to 100
- Default: 23.1
- Function: Saturation amount for HI-MID band

**HI-MID MIX KNOB**
- Range: 0% to 100%
- Default: 100%
- Function: Dry/wet mix for HI-MID band

**HI-MID M/S FOCUS FADER**
- Range: -100 (Side) to 0 (Stereo) to +100 (Mid)
- Default: 0
- Function: Mid/Side emphasis for HI-MID band saturation

**HI-MID ALGORITHM BUTTON**
- Type: Cycle button
- States: TUBE → TAPE → SOLID-STATE → TRANSFORMER → (back to TUBE)
- Default: SOLID-STATE
- Color: Electric blue when active algorithm displayed
- Function: Saturation algorithm type for HI-MID band

---

### BAND 4: HIGH (Treble / Air)

**HIGH ON BUTTON**
- Type: Toggle button
- Color when active: Electric blue
- Default: ON
- Function: Enable/disable HIGH band processing

**HIGH SOLO BUTTON**
- Type: Toggle button
- Color when active: Electric blue
- Default: OFF
- Function: Solo only HIGH band

**HIGH Δ (DELTA) BUTTON**
- Type: Toggle button
- Color when active: RED (#ef4444)
- Default: OFF
- Function: HIGH band delta listen

**HIGH DRIVE KNOB**
- Range: 0 to 100
- Default: 18.0
- Function: Saturation amount for HIGH band

**HIGH MIX KNOB**
- Range: 0% to 100%
- Default: 100%
- Function: Dry/wet mix for HIGH band

**HIGH M/S FOCUS FADER**
- Range: -100 (Side) to 0 (Stereo) to +100 (Mid)
- Default: 0
- Function: Mid/Side emphasis for HIGH band saturation

**HIGH ALGORITHM BUTTON**
- Type: Cycle button
- States: TUBE → TAPE → SOLID-STATE → TRANSFORMER → (back to TUBE)
- Default: TRANSFORMER
- Color: Electric blue when active algorithm displayed
- Function: Saturation algorithm type for HIGH band

---

## 4. LIMITER PANEL

### Meters
**INPUT METER**
- Type: Horizontal LED meter
- Range: -40 dB to 0 dB
- Colors: Dark electric blue → Bright electric blue → Red (peak)

**GR METER (Gain Reduction)**
- Type: Horizontal LED meter
- Range: 0 to -20 dB
- Colors: Dark electric blue → Bright electric blue → Red (heavy limiting)

### Knobs
**THRESHOLD KNOB**
- Range: -40 dB to 0 dB
- Default: -8 dB
- Function: Level at which limiting begins

**GAIN KNOB**
- Range: -12 dB to +12 dB
- Default: +3 dB
- Function: Makeup gain applied before limiter

**ATTACK KNOB**
- Range: 0.01 ms to 10 ms
- Default: 1.5 ms
- Function: Limiter attack time

**CEILING KNOB**
- Range: -3 dB to 0 dB
- Default: 0 dB
- Function: Maximum output level (brick wall ceiling)

**RELEASE KNOB**
- Range: 10 ms to 500 ms
- Default: 59 ms
- Function: Limiter release time

### Toggle Buttons
**ON BUTTON**
- Type: Toggle button
- Color when active: Electric blue
- Default: ON
- Special behavior: Shows "X" in red during Hard Bypass
- Function: Enables/disables limiter

**SOLO BUTTON**
- Type: Toggle button
- Color when active: Electric blue
- Default: OFF
- Function: Solo only limiter output

**Δ (DELTA) BUTTON**
- Type: Toggle button
- Color when active: RED (#ef4444)
- Default: OFF
- Function: Limiter-specific delta listen mode

---

## 5. MASTER PANEL

### Meters
**MASTER OUTPUT METER (L/R)**
- Type: Dual vertical LED meters
- Range: -∞ to 0 dB
- Colors: Dark electric blue (low) → Bright electric blue (mid) → Red (peak)

### LUFS Readouts (digital displays)
**LONG-TERM LUFS**
- Type: Numeric readout
- Range: -∞ to 0 LUFS
- Function: Long-term integrated loudness measurement

**SHORT-TERM LUFS**
- Type: Numeric readout
- Range: -∞ to 0 LUFS
- Function: Short-term (3-second) loudness measurement

**INTEGRATED LUFS**
- Type: Numeric readout
- Range: -∞ to 0 LUFS
- Function: Integrated loudness from playback start

### Harmonic Visualization
**WAVEFORM DISPLAY**
- Type: Visual spectrum display
- Function: Shows harmonic content added by processing

### Knobs
**M TRIM KNOB** (Master Trim)
- Range: -24 dB to +24 dB
- Default: -15 dB
- Function: Pre-master-section gain adjustment

**HARMONICS KNOB**
- Range: 0 to 100
- Default: 24
- Function: Amount of harmonic content added

**SHAPE KNOB**
- Range: 0 to 100
- Default: 18
- Function: Harmonic character/distribution

**DEPTH KNOB**
- Range: 0 to 100
- Default: 24
- Function: Intensity of harmonic processing

**GLOBAL MIX KNOB**
- Range: 0% to 100%
- Default: 100%
- Function: Overall dry/wet mix for entire plugin

**OUTPUT TRIM KNOB**
- Range: -24 dB to +24 dB
- Default: -19 dB
- Function: Final output level adjustment

---

## 6. CLIPPER PANEL

### Knobs
**DRIVE KNOB**
- Range: 0 to 100
- Default: 18
- Function: Amount of clipping/saturation

**SOFTNESS KNOB**
- Range: 0 to 100
- Default: 50
- Function: Soft/hard knee characteristic of clipping (0 = hard, 100 = soft)

**LINK KNOB**
- Range: 0 to 100
- Default: 18
- Function: Stereo linking amount for clipper

### Toggle Buttons
**ON BUTTON**
- Type: Toggle button
- Color when active: Electric blue
- Default: ON
- Special behavior: Shows "X" in red during Hard Bypass
- Function: Enables/disables clipper

**SOLO BUTTON**
- Type: Toggle button
- Color when active: Electric blue
- Default: OFF
- Function: Solo only clipper output

**Δ (DELTA) BUTTON**
- Type: Toggle button
- Color when active: RED (#ef4444)
- Default: OFF
- Function: Clipper-specific delta listen mode

---

## COLOR SCHEME REFERENCE

### Active States
- **Standard Toggle ON**: Electric blue (#06b6d4)
- **Delta Buttons ON**: Red (#ef4444)
- **Compensate Button ON**: Electric blue (#06b6d4)
- **Hard Bypass Flash**: Electric blue (brief)
- **Undo/Redo Flash**: White (brief)
- **Hard Bypass - ON Buttons**: Red with "X" text

### Meters
- **LED Meters (Low)**: Dark electric blue (#06b6d4 at 20% opacity)
- **LED Meters (Mid)**: Bright electric blue (#06b6d4)
- **LED Meters (Peak)**: Red (#ef4444)

### Skeuomorphic Elements
- **Panel Background**: Dark gunmetal gray (#2a2a2a)
- **Metal Texture**: Subtle brushed aluminum effect
- **Screws**: Metallic Phillips-head screws in corners
- **Knobs**: Metal with rotation indicator line
- **Labels**: Light gray engraved-style text

---

## SIGNAL FLOW

```
INPUT → COMPRESSOR → SATURATION → LIMITER → MASTER → CLIPPER → OUTPUT
  ↓         ↓            ↓           ↓          ↓         ↓
 Trim    Dynamics   4-Band Sat    Limiter   Harmonics  Clipper
 Filters  + GR      + Crossover   + Ceiling  + Mix     + Drive
 Mono/Ø                                      + Output
```

---

## PRESET LIST (25 Total)

1. Default
2. Vocal Master
3. Drum Bus
4. Mix Bus Glue
5. Bass Enhancement
6. Mastering Chain
7. Podcast Voice
8. Aggressive Rock
9. Clean Dynamics
10. Vintage Warmth
11. Modern Loudness
12. Gentle Touch
13. Punchy Drums
14. Smooth Jazz
15. EDM Master
16. Analog Heat
17. Transparent
18. Heavy Squeeze
19. Parallel Magic
20. Acoustic Balance
21. Hip Hop Punch
22. Orchestral Glue
23. Radio Ready
24. Subtle Enhancement
25. Maximum Impact

---

## TECHNICAL SPECIFICATIONS

### Parameter Automation
- All knobs, faders, and buttons are automatable
- Preset changes are automatable
- Meters are read-only outputs

### Processing Order
1. Input (Trim, Filters, Mono, Polarity)
2. Compressor (with sidechain filtering)
3. Saturation (4-band multiband)
4. Limiter (with ceiling)
5. Master (Harmonics + Mix)
6. Clipper (final stage)

### Bypass Behavior
- **Hard Bypass**: Instant, complete signal passthrough, all ON buttons flash red with "X"
- **Section Bypass**: Individual sections can be bypassed via ON buttons
- **Solo Mode**: Isolates individual section for monitoring
- **Delta Mode**: Outputs difference between processed and dry signal (inverted polarity)

---

## UI INTERACTION NOTES

### Knobs
- Click and drag vertically to adjust
- Double-click to reset to default value
- Fine adjustment: Hold Shift while dragging
- Rotation indicator shows current value position

### Buttons
- Single click to toggle
- Cycle buttons advance to next state on each click
- Flashing buttons provide visual feedback (250ms duration)

### Meters
- Update in real-time (60 fps recommended)
- Peak hold indicators optional
- Clip indicators at 0 dB (red)

### Visual Feedback
- All active states use electric blue (#06b6d4)
- Delta buttons use red (#ef4444)
- Hard Bypass causes all ON buttons to show red "X"
- Smooth transitions for all state changes (CSS transitions)

---

END OF HIERARCHY DOCUMENT

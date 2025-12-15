# DIGITAL CAPERS - EXACT DIMENSIONS, PLACEMENT & SPECIFICATIONS

## GLOBAL CONTAINER DIMENSIONS

### Main Container
- **Max Width**: `1200px`
- **Container**: `w-full max-w-[1200px]`
- **Outer Padding**: `p-8` (32px all sides)
- **Background**: Gradient `from-gray-800 via-gray-900 to-black`
- **Inner Container**: `bg-gradient-to-b from-gray-800 to-gray-900`
- **Inner Padding**: `p-6` (24px all sides)
- **Border Radius**: `rounded-xl` (12px)
- **Border**: `1px solid black`
- **Box Shadow**: 
  - Inset: `0 0 12px rgba(0, 191, 255, 0.5), 0 0 24px rgba(0, 191, 255, 0.25)`
  - Outer: `0 0 0 0.5px rgb(0, 191, 255), 0 8px 32px rgba(0, 0, 0, 0.8)`

---

## HEADER SECTION

### Layout
- **Container**: `flex justify-between items-start`
- **Bottom Padding**: `pb-4`
- **Bottom Border**: `border-b border-gray-800`
- **Bottom Margin**: `1px`

### Logo Section (Top-Left)
- **Container**: `flex items-center gap-4`
- **Logo Text**: "DIGITAL CAPERS"
- **Font Size**: `text-xl` (20px)
- **Letter Spacing**: `tracking-wider`
- **Padding**: `px-3 py-1` (12px horizontal, 4px vertical)
- **Border Radius**: `rounded`
- **Background**: `linear-gradient(135deg, rgb(0, 191, 255) 0%, rgb(0, 140, 200) 100%)`
- **Text Color**: Black
- **Shadow**: `0 0 20px rgba(0, 191, 255, 0.7), 0 0 40px rgba(0, 191, 255, 0.4), inset 0 1px 0 rgba(255,255,255,0.3)`

### Center Controls
- **Container**: `flex flex-col gap-2 items-center`
- **Inner Row**: `flex gap-2 items-center justify-center`

#### Undo/Redo Buttons
- **Button Spacing**: `gap-2` (8px between buttons)
- **Font Size**: `text-xs` (12px)
- **Padding**: `px-3 py-1` (12px horizontal, 4px vertical)
- **Border Radius**: `rounded` (4px)
- **Letter Spacing**: `tracking-wide`
- **Border**: `1px solid`
- **Active State**: 
  - Background: `from-[rgb(0,191,255)] to-[rgb(0,150,200)]`
  - Border Color: `rgb(0,220,255)`
  - Shadow: `0 0 16px rgba(0,191,255,0.9), inset 0 1px 0 rgba(255,255,255,0.3), inset 0 -1px 2px rgba(0,0,0,0.2)`
- **Inactive State**:
  - Background: `from-gray-700 to-gray-800`
  - Border Color: `gray-600`
  - Shadow: `inset 0 2px 3px rgba(0,0,0,0.5), 0 1px 0 rgba(255,255,255,0.1)`

#### A/B Buttons
- **Same dimensions as Undo/Redo**
- **Active Button**: Electric blue gradient (same as Undo/Redo active)
- **Inactive Button**: Gray gradient (same as Undo/Redo inactive)

#### Preset Dropdown
- **Min Width**: `min-w-[120px]` (120px)
- **Font Size**: `text-xs` (12px)
- **Padding**: `px-3 py-1` (12px horizontal, 4px vertical)
- **Background**: `bg-gray-800`
- **Text Color**: `text-gray-300`
- **Border**: `1px solid border-gray-700`
- **Border Radius**: `rounded` (4px)

#### Oversampling Dropdown
- **Font Size**: `text-xs` (12px)
- **Padding**: `px-3 py-1`
- **Background**: `bg-gray-800`
- **Text Color**: `text-gray-300`
- **Border**: `1px solid border-gray-700`
- **Border Radius**: `rounded`
- **Options**: 4x, 2x, 1x

### Top-Right Controls
- **Container**: `flex gap-2` (8px between buttons)

#### Hard Bypass Button
- **Font Size**: `text-xs` (12px)
- **Padding**: `px-3 py-1`
- **Border Radius**: `rounded`
- **Letter Spacing**: `tracking-wide`
- **Active State**:
  - Background: `from-red-500 to-red-600`
  - Border Color: `border-red-400`
  - Shadow: `0 0 16px rgba(255,50,50,0.9), inset 0 1px 0 rgba(255,255,255,0.2), inset 0 -1px 2px rgba(0,0,0,0.3)`
- **Inactive State**: Same as Undo/Redo inactive

#### Delta Button (Global)
- **Same dimensions as Hard Bypass**
- **Active State**: Red (same as Hard Bypass active)
- **Color**: `#ef4444`

#### Compensate Button
- **Same dimensions as Hard Bypass**
- **Active State**: Electric blue (same as A/B active)
- **Color**: `rgb(0,191,255)`

---

## WAVEFORM DISPLAY SECTION

### Container
- **Bottom Margin**: `mb-4` (16px)
- **Full Width**: Spans entire plugin width
- **Height**: Auto (contains harmonic visualization)

---

## MAIN PANEL SECTION

### Container
- **Layout**: `flex gap-[11px] items-stretch`
- **Panel Spacing**: `11px` between all panels
- **Vertical Alignment**: All panels stretch from top to bottom uniformly

---

## PANEL SPECIFICATIONS

### Panel Component (Shared)
- **Border Radius**: `rounded-lg` (8px)
- **Background**: `from-[#2a2a2a] to-[#1f1f1f]`
- **Border**: `1px solid #1a1a1a`
- **Shadow**: 
  - `inset 0 1px 1px rgba(255, 255, 255, 0.05)`
  - `inset 0 -1px 2px rgba(0, 0, 0, 0.3)`
  - `0 2px 4px rgba(0, 0, 0, 0.5)`
- **Padding**: `p-3` (12px all sides)

### Panel Title
- **Font Size**: `text-[10px]` (10px)
- **Text Transform**: `uppercase`
- **Letter Spacing**: `tracking-widest`
- **Alignment**: `text-center`
- **Color**: `rgb(0, 191, 255)`
- **Bottom Margin**: `mb-3` (12px)
- **Text Shadow**: `0 0 8px rgba(0, 191, 255, 0.6)`

### Panel Screws
- **Size**: `w-2 h-2` (8px × 8px)
- **Position**: Absolute, corners
  - Top-Left: `top-1 left-1`
  - Top-Right: `top-1 right-1`
  - Bottom-Left: `bottom-1 left-1`
  - Bottom-Right: `bottom-1 right-1`
- **Background**: `radial-gradient(circle, #555 0%, #333 70%)`
- **Border**: `1px solid #222`
- **Shadow**: `inset 0 1px 1px rgba(255,255,255,0.2), 0 1px 2px rgba(0,0,0,0.5)`
- **Cross Lines**: 
  - Width: `1px`
  - Color: `#666`
  - Shadow: `0 0 1px rgba(0,0,0,0.5)`

---

## INDIVIDUAL PANEL DIMENSIONS

### 1. INPUT PANEL
- **Width**: `110px`
- **Container**: `flex flex-col items-center gap-2 h-full justify-between`
- **Gap Between Elements**: `gap-2` (8px)

#### Vertical Meters
- **Meter Width**: `w-4` (16px)
- **Meter Padding**: `p-1` (4px)
- **Border Radius**: `rounded`
- **Background**: `bg-gray-800`
- **Segments**: 80 segments
- **Segment Height**: `h-[2px]` each
- **Segment Gap**: `gap-[1px]`
- **Scale Font Size**: `text-[7px]`
- **Meter Spacing**: `gap-2` between L/R meters

#### OVR/DYN Labels
- **Font Size**: `text-[8px]`
- **Text Transform**: `uppercase`
- **Color**: `rgb(0, 191, 255)`
- **Container**: `flex gap-1 items-center`

#### Knobs (Input Panel)
- **Size**: `medium` (default)
  - Width: `w-14` (56px)
  - Height: `h-14` (56px)
- **Label Font Size**: `text-[9px]`
- **Value Display**: 
  - Font Size: `text-[10px]`
  - Min Width: `min-w-[70px]`
  - Max Width: `max-w-[70px]`
  - Padding: `px-2 py-0.5`
  - Background: `bg-gray-900`
  - Text Color: `text-gray-300`
  - Border Radius: `rounded`

#### Buttons (Input Panel)
- **Button Widths**:
  - "Mono": `w-[36px]`
  - "Ø" (Polarity): `w-[24px]`
  - "Δ" (Delta): `w-[24px]`
- **Height**: Auto (text-based)
- **Font Size**: `text-[10px]`
- **Padding**: `py-1` (4px vertical)
- **Border Radius**: `rounded`
- **Border**: `1px solid`
- **Button Spacing**: `gap-1` (4px)

---

### 2. COMPRESSOR PANEL
- **Width**: `178px`
- **Container**: `flex flex-col gap-3 h-full justify-between`
- **Gap Between Elements**: `gap-3` (12px)

#### Top Buttons Row
- **Container**: `flex gap-1 justify-center`
- **Button Widths**:
  - "On": `w-[31px]`
  - "Solo": `w-[36px]`
  - "Δ": `w-[24px]`

#### Compression Waveform Display
- **Full Width**: Spans panel width
- **Height**: Auto-scaled based on content
- **Background**: Dark gradient
- **Border Radius**: `rounded`

#### Gain Reduction Meter
- **Type**: Horizontal meter
- **Height**: `h-4` (16px)
- **Width**: Full panel width
- **Segments**: 30 segments
- **Segment Width**: `w-[2px]` each
- **Segment Gap**: `gap-[1px]`
- **Padding**: `p-1`
- **Background**: `bg-gray-800`
- **Border Radius**: `rounded`
- **Label**: "GR dB"
- **Scale**: -10 to -1 dB

#### Knobs Grid (Compressor)
- **Layout**: `grid grid-cols-2 gap-3`
- **Grid Columns**: 2
- **Gap**: `gap-3` (12px)
- **Knob Arrangement**:
  - Row 1: SC-HPF, Thresh
  - Row 2: Ratio, Attack
  - Row 3: Release, Makeup

#### Stereo Link Fader
- **Label**: "Stereo Link"
- **Type**: Horizontal fader
- **Range**: 0-100%

#### Mode Selectors
- **Container**: `flex items-center gap-3`
- **Dropdowns**: 
  - Label Font Size: `text-[9px]`
  - Color: `rgb(0, 191, 255)`
  - Dropdown Background: `bg-gray-800`
  - Dropdown Text: `text-gray-300`
  - Dropdown Font Size: `text-xs`
  - Dropdown Padding: `px-3 py-1`
  - Border: `1px solid border-gray-700`

---

### 3. SATURATION PANEL
- **Width**: `424px`
- **Container**: `flex flex-col gap-3 h-full justify-between`
- **Gap Between Elements**: `gap-3` (12px)

#### Split Knobs Row
- **Container**: `flex items-end justify-around`
- **Min Height**: `60px`
- **Knobs**: Low Split, Mid Split, High Split
- **Spacing**: Evenly distributed with `justify-around`

#### Saturation Bands Grid
- **Layout**: `grid grid-cols-4 gap-2`
- **Grid Columns**: 4 (one per band)
- **Gap**: `gap-2` (8px)
- **Bands**: LOW, LO-MID, HI-MID, HIGH

#### Band Component (Each)
- **Container**: `flex flex-col gap-2`
- **Border**: `1px solid #333`
- **Border Radius**: `rounded`
- **Padding**: `p-2` (8px)
- **Background**: `from-gray-800 to-gray-900`

##### Band Elements
- **Label**: 
  - Font Size: `text-[8px]`
  - Color: `rgb(0, 191, 255)`
  - Text Transform: `uppercase`
- **Buttons**: ON, SOLO, Δ
  - Spacing: `gap-1`
- **Drive Knob**: Small size
  - Width: `w-12` (48px)
  - Height: `h-12` (48px)
- **Mix Knob**: Small size
- **M/S Focus Fader**: Horizontal fader (-100 to +100)
- **Algorithm Button**: Cycles through TUBE, TAPE, SOLID-STATE, TRANSFORMER

#### Bottom Section
- **Container**: `flex flex-col items-center pt-2 border-t border-gray-600 gap-2`
- **Border Top**: `1px solid border-gray-600`
- **Padding Top**: `pt-2` (8px)

##### SAT MIX Fader
- **Width**: `w-[calc(100%-10px)]`
- **Label**: "SAT MIX"

##### Bottom Buttons
- **Container**: `flex gap-1 justify-center`
- **Buttons**: On, Solo, Δ

---

### 4. LIMITER PANEL
- **Width**: `130px`
- **Container**: `flex flex-col items-center gap-3 h-full justify-between`
- **Gap Between Elements**: `gap-3` (12px)

#### Top Buttons
- **Container**: `flex gap-1`
- **Buttons**: On, Solo, Δ

#### Input Meter
- **Type**: Horizontal meter
- **Label**: "INPUT dB"
- **Range**: -40 to 0 dB
- **Height**: `h-4`
- **Width**: Full panel width

#### Gain Reduction Meter
- **Type**: Horizontal meter
- **Label**: "GR dB"
- **Is Gain Reduction**: True (fills right to left in red)
- **Height**: `h-4`
- **Width**: Full panel width

#### Knobs (Limiter)
- **Size**: Tiny
  - Width: `w-10` (40px)
  - Height: `h-10` (40px)
- **Knobs**: Threshold, Gain, Attack, Ceiling, Release
- **Spacing**: Vertical stack with `gap-3`

---

### 5. MASTER PANEL
- **Width**: `148px`
- **Container**: `flex flex-col items-center gap-3 h-full justify-between`
- **Gap Between Elements**: `gap-3` (12px)

#### Vertical Meters Section
- **Container**: `flex flex-1 min-h-0 items-center relative w-full`
- **Meters Container**: 
  - Position: `absolute left-1/2 top-0 bottom-0`
  - Transform: `translateX(-50%)`
  - Layout: `flex gap-2 items-center h-full`
- **Meters**: L and R
  - Show Scale: False
  - Full height of available space

#### LUFS Readouts Section
- **Container**: `grid grid-cols-2 gap-2`
- **Labels**:
  - Font Size: `text-[9px]`
  - Color: `rgb(0, 191, 255)`
  - Text Transform: `uppercase`
  - Bottom Margin: `mb-1`

##### Individual LUFS Display
- **Background**: `bg-gray-900`
- **Text Color**: `text-gray-300`
- **Font Size**: `text-[11px]`
- **Padding**: `px-2 py-1`
- **Border Radius**: `rounded`
- **Text Shadow**: `0 0 4px rgba(0,191,255,0.5)`
- **Font Family**: Monospace
- **Alignment**: Center
- **Displays**: 
  - Long-Term LUFS
  - Short-Term LUFS
  - Integrated LUFS

#### Harmonic Visualization
- **Full Width**: Spans panel width
- **Shows**: Harmonic content visualization
- **Type**: Waveform/spectrum display

#### Knobs Grid (Master)
- **Layout**: `grid grid-cols-2 gap-2`
- **Grid Columns**: 2
- **Gap**: `gap-2` (8px)
- **Knobs**:
  - Row 1: M Trim, Harmonics
  - Row 2: Shape, Depth
  - Row 3: Global Mix, Output Trim

---

### 6. CLIPPER PANEL
- **Width**: `125px`
- **Container**: `flex flex-col items-center gap-3 h-full justify-between`
- **Gap Between Elements**: `gap-3` (12px)

#### Top Buttons
- **Container**: `flex gap-1`
- **Buttons**: On, Solo, Δ

#### Knobs (Clipper)
- **Size**: Small
  - Width: `w-12` (48px)
  - Height: `h-12` (48px)
- **Knobs**: Drive, Softness, Link
- **Spacing**: Vertical stack with `gap-3`

---

## KNOB SPECIFICATIONS

### Knob Sizes
```
tiny:   w-10 h-10  (40px × 40px)
small:  w-12 h-12  (48px × 48px)
medium: w-14 h-14  (56px × 56px)
large:  w-16 h-16  (64px × 64px)
```

### Knob Structure
- **Outer Ring**: 
  - Background: `from-gray-500 via-gray-600 to-gray-700`
  - Shadow: Large outer shadow
  - Border Radius: Full circle
- **Inner Ring**: 
  - Inset: `2px` from outer edge
  - Background: `from-gray-700 via-gray-800 to-gray-900`
  - Shadow: Inner shadow for depth
- **Rotation Range**: -135° to +135° (270° total arc)
- **Indicator Line**:
  - Width: `2px`
  - Height: `35%` of knob radius
  - Position: Top `15%` from center
  - Color: `rgb(0, 191, 255)` (active) or `rgb(107, 114, 128)` (gray/disabled)
  - Shadow: `0 0 6px rgba(0, 191, 255, 0.8), 0 0 10px rgba(0, 191, 255, 0.4)`
- **Center Cap**:
  - Inset: `30%` from edge
  - Background: `from-gray-600 to-gray-800`

### Knob LEDs (Optional)
- **LED Count**: 22 (default)
- **LED Size**: `3px × 3px`
- **LED Arc**: 270° (from 7 o'clock to 5 o'clock, avoiding bottom gap)
- **LED Radius**: 18px from center
- **LED Color (Active)**: `rgb(0, 191, 255)`
- **LED Color (Inactive)**: `rgb(50, 50, 50)`
- **LED Shadow (Active)**: `0 0 3px rgba(0, 191, 255, 0.8), 0 0 6px rgba(0, 191, 255, 0.4)`

### Knob Value Display
- **Font Size**: `text-[10px]`
- **Min Width**: `70px`
- **Max Width**: `70px`
- **Padding**: `px-2 py-0.5` (8px horizontal, 2px vertical)
- **Background**: `bg-gray-900`
- **Text Color**: `text-gray-300`
- **Border Radius**: `rounded`
- **Alignment**: Center
- **Edit Mode Border**: `1px solid border-amber-500`

---

## BUTTON SPECIFICATIONS

### Toggle Buttons
- **Font Size**: `text-[10px]`
- **Padding**: `py-1` (4px vertical)
- **Border Radius**: `rounded` (4px)
- **Border**: `1px solid`
- **Transition**: All properties

#### Button Widths
```
"On":    w-[31px]
"Solo":  w-[36px]
"Mono":  w-[36px]
"Link":  w-[36px]
"Δ":     w-[24px]
"Ø":     w-[24px]
"S":     w-[24px]
```

#### Active State (Blue)
- **Background**: `from-[rgb(0,191,255)] to-[rgb(0,150,200)]`
- **Text Color**: Black
- **Border Color**: `rgb(0,220,255)`
- **Shadow**: `0 0 16px rgba(0,191,255,0.9), inset 0 1px 0 rgba(255,255,255,0.3), inset 0 -1px 2px rgba(0,0,0,0.2)`

#### Active State (Red - Delta)
- **Background**: `from-red-500 to-red-600`
- **Text Color**: White
- **Border Color**: `border-red-400`
- **Shadow**: `0 0 16px rgba(255,50,50,0.9), inset 0 1px 0 rgba(255,255,255,0.2), inset 0 -1px 2px rgba(0,0,0,0.3)`

#### Inactive State
- **Background**: `from-gray-700 to-gray-800`
- **Text Color**: `text-gray-400`
- **Border Color**: `border-gray-600`
- **Shadow**: `inset 0 2px 3px rgba(0,0,0,0.5), 0 1px 0 rgba(255,255,255,0.1)`

#### Hard Bypass State (Forced Red)
- **All "On" buttons**: Display "X" instead of "On"
- **Color**: Red (same as Delta active)
- **Animation**: `animate-fast-pulse`

---

## METER SPECIFICATIONS

### Vertical Meters
- **Width**: `w-4` (16px)
- **Padding**: `p-1` (4px)
- **Border Radius**: `rounded`
- **Background**: `bg-gray-800`
- **Segments**: 80 segments
- **Segment Height**: `h-[2px]` each
- **Segment Gap**: `gap-[1px]`
- **Fill Direction**: Bottom to top

#### LED Colors (Vertical)
- **Low (0-85%)**: `bg-[rgb(0,191,255)]` with shadow `0 0 4px rgba(0,191,255,1)`
- **Peak (85-100%)**: `bg-red-500` with shadow `0 0 3px rgba(239,68,68,0.9)`
- **Inactive**: `bg-gray-700`

#### Scale Labels (If Shown)
- **Font Size**: `text-[7px]`
- **Color**: `rgb(0, 191, 255)`
- **Spacing**: Distributed evenly (0, 10, 20, 30, 40, 50, 60)
- **Padding**: `py-2`

### Horizontal Meters
- **Height**: `h-4` (16px)
- **Padding**: `p-1` (4px)
- **Border Radius**: `rounded`
- **Background**: `bg-gray-800`
- **Segments**: 30 segments
- **Segment Width**: `w-[2px]` each
- **Segment Gap**: `gap-[1px]`
- **Border Radius (Segment)**: `rounded-sm`

#### LED Colors (Horizontal - Normal)
- **Low (0-50%)**: `bg-[rgb(0,191,255)]` with shadow `0 0 4px rgba(0,191,255,1)`
- **Mid (50-70%)**: `bg-orange-500` with shadow `0 0 3px rgba(249,115,22,0.9)`
- **High (70-100%)**: `bg-red-500` with shadow `0 0 3px rgba(239,68,68,0.9)`
- **Inactive**: `bg-gray-700`

#### LED Colors (Horizontal - Gain Reduction)
- **Fill Direction**: Right to left
- **Color**: `bg-red-500` with shadow `0 0 3px rgba(239,68,68,0.9)`

#### LED Colors (Horizontal - Input)
- **Fill Direction**: Left to right
- **Color**: `bg-[rgb(0,191,255)]` with shadow `0 0 4px rgba(0,191,255,1)`

#### Scale Labels
- **Font Size**: `text-[9px]`
- **Color**: White (dB scales) or `rgb(0, 191, 255)` (text labels)
- **Padding**: `px-1`
- **Spacing**: Distributed evenly

---

## FADER SPECIFICATIONS

### Horizontal Fader
- **Track Height**: `h-2` (8px)
- **Track Background**: `bg-gray-800`
- **Track Border**: `1px solid #333`
- **Track Border Radius**: `rounded-full`
- **Track Shadow**: `inset 0 1px 3px rgba(0,0,0,0.5)`

#### Fader Handle
- **Width**: `w-3` (12px)
- **Height**: `h-4` (16px)
- **Background**: `from-gray-500 to-gray-700`
- **Border**: `1px solid #555`
- **Border Radius**: `rounded-sm`
- **Shadow**: `0 2px 4px rgba(0,0,0,0.4), inset 0 1px 0 rgba(255,255,255,0.2)`
- **Cursor**: `cursor-pointer`

#### Fill Track
- **Height**: Same as track (`h-2`)
- **Background**: `bg-[rgb(0,191,255)]`
- **Border Radius**: `rounded-l-full`
- **Shadow**: `0 0 4px rgba(0,191,255,0.6)`

#### Label
- **Font Size**: `text-[9px]`
- **Color**: `rgb(0, 191, 255)` (active) or `#6b7280` (disabled)
- **Text Transform**: `uppercase`
- **Letter Spacing**: `tracking-wide`
- **Alignment**: Center
- **Bottom Margin**: `mb-1`

---

## COLOR PALETTE

### Primary Colors
- **Electric Blue**: `rgb(0, 191, 255)` / `#00bfff` / `#06b6d4`
- **Red**: `#ef4444`
- **Dark Electric Blue**: `rgb(0, 150, 200)`
- **Light Electric Blue**: `rgb(0, 220, 255)`

### Panel Colors
- **Panel Background**: `from-[#2a2a2a] to-[#1f1f1f]`
- **Panel Border**: `#1a1a1a`
- **Dark Background**: `bg-gray-900` / `#111827`
- **Mid Background**: `bg-gray-800` / `#1f2937`
- **Light Background**: `from-gray-700 to-gray-800`

### Text Colors
- **Label Active**: `rgb(0, 191, 255)`
- **Label Inactive**: `#6b7280` (gray-500)
- **Value Text**: `text-gray-300` / `#d1d5db`
- **Disabled Text**: `text-gray-500` / `#6b7280`

### Metal/Knob Colors
- **Outer Metal**: `from-gray-500 via-gray-600 to-gray-700`
- **Inner Metal**: `from-gray-700 via-gray-800 to-gray-900`
- **Center Cap**: `from-gray-600 to-gray-800`
- **Screw Metal**: `radial-gradient(circle, #555 0%, #333 70%)`
- **Screw Border**: `#222`
- **Screw Cross**: `#666`

### LED Colors
- **Active Blue LED**: `rgb(0, 191, 255)`
- **Inactive LED**: `rgb(50, 50, 50)`
- **Active Red LED**: `rgb(239, 68, 68)`
- **Orange LED**: `rgb(249, 115, 22)`
- **Dark Gray LED**: `rgb(75, 75, 75)`

### Shadow Definitions
- **Blue Glow**: `0 0 16px rgba(0,191,255,0.9)`
- **Red Glow**: `0 0 16px rgba(255,50,50,0.9)`
- **LED Blue**: `0 0 4px rgba(0,191,255,1)`
- **LED Red**: `0 0 3px rgba(239,68,68,0.9)`
- **Panel Inset**: `inset 0 1px 1px rgba(255, 255, 255, 0.05), inset 0 -1px 2px rgba(0, 0, 0, 0.3)`
- **Panel Drop**: `0 2px 4px rgba(0, 0, 0, 0.5)`

---

## TYPOGRAPHY

### Font Sizes
```
text-[7px]   - 7px  (meter scales)
text-[8px]   - 8px  (small labels, OVR/DYN)
text-[9px]   - 9px  (knob labels, panel labels)
text-[10px]  - 10px (button text, knob values)
text-[11px]  - 11px (LUFS displays)
text-xs      - 12px (header buttons, dropdowns)
text-xl      - 20px (logo)
```

### Letter Spacing
```
tracking-wide      - 0.025em (buttons)
tracking-wider     - 0.05em  (logo)
tracking-widest    - 0.1em   (panel titles)
```

### Text Transforms
- **Uppercase**: All labels, panel titles, button text
- **Normal**: Values, readouts, dropdown options

---

## SPACING & LAYOUT

### Gap Spacing
```
gap-[1px]  - 1px   (LED segments)
gap-1      - 4px   (buttons, small elements)
gap-2      - 8px   (general spacing, panel elements)
gap-3      - 12px  (section spacing)
gap-4      - 16px  (header elements)
gap-[11px] - 11px  (main panel spacing)
```

### Padding
```
p-1     - 4px  all sides (meters)
p-2     - 8px  all sides (band containers)
p-3     - 12px all sides (panels)
p-6     - 24px all sides (main container)
p-8     - 32px all sides (outer container)
px-2    - 8px  horizontal
px-3    - 12px horizontal
py-1    - 4px  vertical
py-2    - 8px  vertical
pt-2    - 8px  top
pb-4    - 16px bottom
```

### Margins
```
mb-1  - 4px  bottom
mb-3  - 12px bottom
mb-4  - 16px bottom
```

---

## RESPONSIVE BEHAVIOR

### Container Constraints
- **Maximum Width**: 1200px
- **Minimum Width**: Auto (based on panel content)
- **Centering**: `flex items-center justify-center`
- **Vertical Stretch**: All panels use `items-stretch` to fill height uniformly

### Panel Flexibility
- **All Panels**: Fixed widths but flexible heights
- **Height Distribution**: `justify-between` ensures even vertical spacing
- **Meter Flexibility**: `flex-1 min-h-0` for vertical meters to fill available space

---

## ANIMATION & TRANSITIONS

### Transition Classes
- **All Buttons**: `transition-all` (all properties)
- **All Knobs**: Rotation on drag
- **LEDs**: `transition-all duration-150`
- **Hard Bypass Pulse**: `animate-fast-pulse`

### Animation Timings
- **Flash Duration**: 250ms (Undo/Redo, Hard Bypass flash)
- **LED Transition**: 150ms
- **Hover Transitions**: Default CSS transition

---

## SPECIAL BEHAVIORS

### Hard Bypass
- **When Active**:
  - All "ON" buttons display "X" instead of "On"
  - All "ON" buttons turn red
  - All "ON" buttons pulse with `animate-fast-pulse`
  - Hard Bypass button glows red
- **Flash Duration**: Brief (250ms)

### Delta Buttons
- **Color**: Always red when active (`#ef4444`)
- **Global vs Local**: Both use same red color
- **Shadow**: Red glow when active

### Disabled States
- **Text Color**: `#6b7280` (gray-500)
- **LED Color**: `rgb(75, 75, 75)` (dark gray)
- **All Elements**: Grayed out, no glow effects

---

## Z-INDEX LAYERS

### Layering Order (Front to Back)
1. **Header**: Top layer
2. **Waveform Display**: Below header
3. **Panels**: Base layer
4. **Panel Screws**: Above panel background
5. **Panel Content**: Above screws
6. **Knob Indicator**: Rotates on top of LEDs
7. **Center Cap**: Top of knob

---

## BORDER RADIUS VALUES

```
rounded-sm     - 2px  (meter segments)
rounded        - 4px  (buttons, inputs, displays)
rounded-lg     - 8px  (panels)
rounded-xl     - 12px (main container)
rounded-full   - 50%  (knobs, LEDs, fader tracks)
```

---

## SUMMARY OF KEY MEASUREMENTS

### Panel Widths (Total: ~1200px with gaps)
```
Input:       110px
Compressor:  178px
Saturation:  424px
Limiter:     130px
Master:      148px
Clipper:     125px
Gaps (5):    55px (11px × 5)
TOTAL:       ~1170px
```

### Component Heights
- **Knob Tiny**: 40px
- **Knob Small**: 48px
- **Knob Medium**: 56px
- **Knob Large**: 64px
- **Button**: Auto (text + 4px padding)
- **Horizontal Meter**: 16px
- **Vertical Meter**: Flexible (fills available space)
- **Fader Track**: 8px
- **Fader Handle**: 16px

### Font Sizes
- **Smallest**: 7px (meter scales)
- **Largest**: 20px (logo)
- **Most Common**: 9-10px (labels, values)

---

END OF DIMENSIONS & PLACEMENT DOCUMENT

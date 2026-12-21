# Moving Head effect

XML: `<Effect name="Moving Head" .../>`. Settings go in `<EffectDB>`; colours in `<ColorPalettes>`.

## Mode tabs

- `E_NOTEBOOK2` = one of 'Color', 'ColorWheel' (default 'Color').
  - ColorWheel: `E_CHECKBOX_AUTO_SHUTTER`
- `E_NOTEBOOK1` = one of 'Position', 'Dimmer', 'Pathing', 'Pattern', 'Control', 'Beam', 'Link', 'Status' (default 'Position').
  - Position: `E_SLIDER_MHPan`, `E_SLIDER_MHTilt`, `E_SLIDER_MHPanOffset`, `E_SLIDER_MHTiltOffset`, `E_SLIDER_MHGroupings`, `E_SLIDER_MHCycles`
  - Pathing: `E_TEXTCTRL_MHPathDef`, `E_SLIDER_MHPathScale`, `E_SLIDER_MHTimeOffset`, `E_CHECKBOX_MHIgnorePan`, `E_CHECKBOX_MHIgnoreTilt`
  - Pattern: `E_CHECKBOX_MHPatternEnable`, `E_CHOICE_MHPattern`, `E_SLIDER_MHPatternWidth`, `E_SLIDER_MHPatternHeight`, `E_SLIDER_MHPatternXOffset`, `E_SLIDER_MHPatternYOffset`, `E_SLIDER_MHPatternRotation`, `E_SLIDER_MHPatternStartOffset`, `E_SLIDER_MHPatternPhaseOffset`, `E_SLIDER_MHPatternXFreq`, `E_SLIDER_MHPatternYFreq`, `E_SLIDER_MHPatternXPhase`, `E_SLIDER_MHPatternYPhase`
  - Control: `E_CHECKBOX_AUTO_SHUTTER`, `E_CHECKBOX_MHShutterEnable`
  - Beam: `E_CHECKBOX_MHZoomEnable`, `E_SLIDER_MHZoom`, `E_CHECKBOX_MHIrisEnable`, `E_SLIDER_MHIris`, `E_CHECKBOX_MHFocusEnable`, `E_SLIDER_MHFocus`, `E_CHECKBOX_MHFrostEnable`, `E_SLIDER_MHFrost`, `E_CHECKBOX_MHStrobeEnable`, `E_SLIDER_MHStrobe`, `E_CHECKBOX_MHGobo1Enable`, `E_TEXTCTRL_MHGobo1`, `E_CHECKBOX_MHGobo1RotateEnable`, `E_SLIDER_MHGobo1Rotate`, `E_CHECKBOX_MHGobo1ShakeEnable`, `E_SLIDER_MHGobo1Shake`, `E_CHECKBOX_MHGobo2Enable`, `E_TEXTCTRL_MHGobo2`, `E_CHECKBOX_MHGobo2RotateEnable`, `E_SLIDER_MHGobo2Rotate`, `E_CHECKBOX_MHGobo2ShakeEnable`, `E_SLIDER_MHGobo2Shake`, `E_CHECKBOX_MHPrismEnable`, `E_TEXTCTRL_MHPrism`, `E_CHECKBOX_MHPrismRotateEnable`, `E_SLIDER_MHPrismRotate`, `E_CHECKBOX_MHColorScrollEnable`, `E_SLIDER_MHColorScroll`
  - Link: `E_CHECKBOX_MHLinkToNext`

## Settings

| Key | Type | Default | Range / options | Notes |
|---|---|---|---|---|
| `E_SLIDER_MHPan` | float | 0 | -180 .. 180 (raw -1800 .. 1800, divisor 10) | [VC: `E_VALUECURVE_MHPan`] [raw int = value x 10 (e.g. 1.0 -> 10)] The horizontal pan angle in degrees for the moving head fixture. Controls left/right beam positioning. |
| `E_SLIDER_MHTilt` | float | 0 | -180 .. 180 (raw -1800 .. 1800, divisor 10) | [VC: `E_VALUECURVE_MHTilt`] [raw int = value x 10 (e.g. 1.0 -> 10)] The vertical tilt angle in degrees for the moving head fixture. Controls up/down beam positioning. |
| `E_SLIDER_MHPanOffset` | float | 0 | -180 .. 180 (raw -1800 .. 1800, divisor 10) | [VC: `E_VALUECURVE_MHPanOffset`] [raw int = value x 10 (e.g. 1.0 -> 10)] Pan offset in degrees applied incrementally across grouped fixtures, fanning them apart horizontally. Creates a spread effect when multiple heads are grouped. |
| `E_SLIDER_MHTiltOffset` | float | 0 | -180 .. 180 (raw -1800 .. 1800, divisor 10) | [VC: `E_VALUECURVE_MHTiltOffset`] [raw int = value x 10 (e.g. 1.0 -> 10)] Tilt offset in degrees applied incrementally across grouped fixtures, fanning them apart vertically. Creates a spread effect when multiple heads are grouped. |
| `E_SLIDER_MHGroupings` | int | 1 | 1 .. 6 | [VC: `E_VALUECURVE_MHGroupings`] Number of fixture groupings for fan offset distribution. Fixtures within the same group share the same pan/tilt, with fan offsets applied between groups. |
| `E_SLIDER_MHCycles` | float | 1 | 0 .. 10 (raw 0 .. 100, divisor 10) | [raw int = value x 10 (e.g. 1.0 -> 10)] Number of full movement cycles to complete over the effect duration. Controls how many times a pathing animation repeats. |
| `E_TEXTCTRL_MHPathDef` | string |  |  | Encoded definition string for the movement path. Defines waypoints and curves that the moving head beam follows over time. |
| `E_SLIDER_MHPathScale` | float | 0 | -10 .. 10 (raw -100 .. 100, divisor 10) | [VC: `E_VALUECURVE_MHPathScale`] [raw int = value x 10 (e.g. 1.0 -> 10)] Scales the size of the movement path. Positive values enlarge the path, negative values shrink it, and zero uses the default size. |
| `E_SLIDER_MHTimeOffset` | float | 0 | -100 .. 100 (raw -1000 .. 1000, divisor 10) | [VC: `E_VALUECURVE_MHTimeOffset`] [raw int = value x 10 (e.g. 1.0 -> 10)] Shifts the starting point in time along the movement path. Use to stagger multiple fixtures following the same path at different phases. |
| `E_CHECKBOX_MHIgnorePan` | bool | 0 |  | When enabled, the pan component of the path is ignored, keeping the fixture at its current horizontal position while only tilt changes. |
| `E_CHECKBOX_MHIgnoreTilt` | bool | 0 |  | When enabled, the tilt component of the path is ignored, keeping the fixture at its current vertical position while only pan changes. |
| `E_CHECKBOX_AUTO_SHUTTER` | bool | 0 |  | When enabled, the fixture shutter automatically opens when the dimmer is above zero and closes when the dimmer is zero, preventing unwanted light leaks during repositioning. |
| `E_CHECKBOX_MHShutterEnable` | bool | 0 |  | Holds the fixture shutter open at the model's Shutter On value for the whole effect. Auto Shutter still takes over when it is active. |
| `E_CHECKBOX_MHZoomEnable` | bool | 0 |  | Drives the fixture's zoom channel. Needs a Zoom channel on the model. |
| `E_SLIDER_MHZoom` | int | 50 | 0 .. 100 | [VC: `E_VALUECURVE_MHZoom`] Beam size in percent of the fixture's zoom range: 0 is its narrowest beam, 100 its widest. |
| `E_CHECKBOX_MHIrisEnable` | bool | 0 |  | Drives the fixture's iris channel. Needs an Iris channel on the model. |
| `E_SLIDER_MHIris` | int | 100 | 0 .. 100 | [VC: `E_VALUECURVE_MHIris`] How far open the iris is: 100 is fully open. |
| `E_CHECKBOX_MHFocusEnable` | bool | 0 |  | Drives the fixture's focus channel. Needs a Focus channel on the model. |
| `E_SLIDER_MHFocus` | int | 50 | 0 .. 100 | [VC: `E_VALUECURVE_MHFocus`] Position along the focus travel. The preview is sharpest at the model's Focus Sharp point. |
| `E_CHECKBOX_MHFrostEnable` | bool | 0 |  | Drives the fixture's frost channel. Needs a Frost channel on the model. |
| `E_SLIDER_MHFrost` | int | 0 | 0 .. 100 | [VC: `E_VALUECURVE_MHFrost`] Amount of frost: softens and widens the beam. |
| `E_CHECKBOX_MHStrobeEnable` | bool | 0 |  | Writes a strobe rate to the shutter. Needs a Strobe range in the model's Shutter Ranges. |
| `E_SLIDER_MHStrobe` | float | 50 | 0 .. 50 (raw 0 .. 500, divisor 10) | [VC: `E_VALUECURVE_MHStrobe`] [raw int = value x 10 (e.g. 1.0 -> 10)] Strobe rate in flashes per second, clamped to the fixture's strobe range. 0 holds the shutter open. |
| `E_CHECKBOX_MHGobo1Enable` | bool | 0 |  | Selects a gobo on the fixture's gobo wheel 1. Needs gobo wheel 1 on the model. |
| `E_TEXTCTRL_MHGobo1` | enum |  | (dynamic: goboSlots1) | The gobo slot to show, by the name the model's gobo wheel 1 gives it (or its 1-based number). |
| `E_CHECKBOX_MHGobo1RotateEnable` | bool | 0 |  | Turns gobo wheel 1's gobo. Needs a rotation channel on that wheel. |
| `E_SLIDER_MHGobo1Rotate` | float | 0 | -120 .. 120 (raw -1200 .. 1200, divisor 10) | [VC: `E_VALUECURVE_MHGobo1Rotate`] [raw int = value x 10 (e.g. 1.0 -> 10)] Gobo rotation in revolutions per minute; negative turns counter-clockwise, 0 indexes the gobo to 0 degrees. Clamped to the fixture's speeds. |
| `E_CHECKBOX_MHGobo1ShakeEnable` | bool | 0 |  | Shakes the selected gobo. Needs a shake range for that slot on gobo wheel 1. |
| `E_SLIDER_MHGobo1Shake` | float | 50 | 0 .. 20 (raw 0 .. 200, divisor 10) | [VC: `E_VALUECURVE_MHGobo1Shake`] [raw int = value x 10 (e.g. 1.0 -> 10)] Gobo shake rate in shakes per second, clamped to the fixture's shake range for the slot. |
| `E_CHECKBOX_MHGobo2Enable` | bool | 0 |  | Selects a gobo on the fixture's gobo wheel 2. Needs gobo wheel 2 on the model. |
| `E_TEXTCTRL_MHGobo2` | enum |  | (dynamic: goboSlots2) | The gobo slot to show, by the name the model's gobo wheel 2 gives it (or its 1-based number). |
| `E_CHECKBOX_MHGobo2RotateEnable` | bool | 0 |  | Turns gobo wheel 2's gobo. Needs a rotation channel on that wheel. |
| `E_SLIDER_MHGobo2Rotate` | float | 0 | -120 .. 120 (raw -1200 .. 1200, divisor 10) | [VC: `E_VALUECURVE_MHGobo2Rotate`] [raw int = value x 10 (e.g. 1.0 -> 10)] Gobo rotation in revolutions per minute; negative turns counter-clockwise, 0 indexes the gobo to 0 degrees. Clamped to the fixture's speeds. |
| `E_CHECKBOX_MHGobo2ShakeEnable` | bool | 0 |  | Shakes the selected gobo. Needs a shake range for that slot on gobo wheel 2. |
| `E_SLIDER_MHGobo2Shake` | float | 50 | 0 .. 20 (raw 0 .. 200, divisor 10) | [VC: `E_VALUECURVE_MHGobo2Shake`] [raw int = value x 10 (e.g. 1.0 -> 10)] Gobo shake rate in shakes per second, clamped to the fixture's shake range for the slot. |
| `E_CHECKBOX_MHPrismEnable` | bool | 0 |  | Puts a prism slot in the beam (or takes it out). Needs a prism channel on the model. |
| `E_TEXTCTRL_MHPrism` | enum |  | (dynamic: prismSlots) | The prism slot, by the name the model gives it (or its 1-based number); "Off" picks the slot with no prism. |
| `E_CHECKBOX_MHPrismRotateEnable` | bool | 0 |  | Turns the prism. Needs a prism rotation channel. |
| `E_SLIDER_MHPrismRotate` | float | 0 | -120 .. 120 (raw -1200 .. 1200, divisor 10) | [VC: `E_VALUECURVE_MHPrismRotate`] [raw int = value x 10 (e.g. 1.0 -> 10)] Prism rotation in revolutions per minute; negative turns counter-clockwise, 0 indexes it to 0 degrees. Clamped to the fixture's speeds. |
| `E_CHECKBOX_MHColorScrollEnable` | bool | 0 |  | Spins the colour wheel continuously, overriding the colour. Needs a scroll range on the model's colour wheel. |
| `E_SLIDER_MHColorScroll` | float | 100 | -120 .. 120 (raw -1200 .. 1200, divisor 10) | [VC: `E_VALUECURVE_MHColorScroll`] [raw int = value x 10 (e.g. 1.0 -> 10)] Colour wheel speed in turns per minute; negative turns it backwards. Clamped to the fixture's scroll speeds. |
| `E_CHECKBOX_MHPatternEnable` | bool | 0 |  | Drives Pan/Tilt from a parametric shape generator instead of (or on top of) the waypoint path. |
| `E_CHOICE_MHPattern` | enum | Circle | Circle, Eight, Line, Line2, Diamond, Square, SquareChoppy, SquareTrue, Leaf, Lissajous | Parametric shape the beam traces over the effect duration. Modelled on QLC+ EFX shapes. |
| `E_SLIDER_MHPatternWidth` | int | 90 | 0 .. 180 | Half-width of the pattern in pan degrees. |
| `E_SLIDER_MHPatternHeight` | int | 45 | 0 .. 180 | Half-height of the pattern in tilt degrees. |
| `E_SLIDER_MHPatternXOffset` | int | 0 | -180 .. 180 | Pan-axis centre of the pattern in degrees. |
| `E_SLIDER_MHPatternYOffset` | int | 0 | -180 .. 180 | Tilt-axis centre of the pattern in degrees. |
| `E_SLIDER_MHPatternRotation` | int | 0 | 0 .. 360 | [VC: `E_VALUECURVE_MHPatternRotation`] Rotates the whole pattern about its centre, in degrees. Animate it with a value curve to spin the shape over the effect. |
| `E_SLIDER_MHPatternStartOffset` | int | 0 | 0 .. 360 | Shifts where along the shape the beam starts, in degrees. |
| `E_SLIDER_MHPatternPhaseOffset` | int | 0 | -360 .. 360 | Staggers grouped fixtures along the shape so they chase each other around it. Only meaningful for a model group. |
| `E_SLIDER_MHPatternXFreq` | int | 2 | 0 .. 32 | Lissajous only: pan-axis frequency multiplier. |
| `E_SLIDER_MHPatternYFreq` | int | 3 | 0 .. 32 | Lissajous only: tilt-axis frequency multiplier. |
| `E_SLIDER_MHPatternXPhase` | int | 90 | 0 .. 360 | Lissajous only: pan-axis phase in degrees. |
| `E_SLIDER_MHPatternYPhase` | int | 0 | 0 .. 360 | Lissajous only: tilt-axis phase in degrees. |
| `E_CHECKBOX_MHLinkToNext` | bool | 0 |  | Snaps every active head's Pan/Tilt to where the next Moving Head effect on this row starts, and forces the Dimmer to 0 so the head moves into position dark. |
| `E_TEXTCTRL_MH1_Settings` | string |  |  | Per-fixture override settings for moving head fixture 1. Stores individual pan, tilt, and other parameters that differ from the group defaults. |
| `E_TEXTCTRL_MH2_Settings` | string |  |  | Per-fixture override settings for moving head fixture 2. |
| `E_TEXTCTRL_MH3_Settings` | string |  |  | Per-fixture override settings for moving head fixture 3. |
| `E_TEXTCTRL_MH4_Settings` | string |  |  | Per-fixture override settings for moving head fixture 4. |
| `E_TEXTCTRL_MH5_Settings` | string |  |  | Per-fixture override settings for moving head fixture 5. |
| `E_TEXTCTRL_MH6_Settings` | string |  |  | Per-fixture override settings for moving head fixture 6. |
| `E_TEXTCTRL_MH7_Settings` | string |  |  | Per-fixture override settings for moving head fixture 7. |
| `E_TEXTCTRL_MH8_Settings` | string |  |  | Per-fixture override settings for moving head fixture 8. |

## Visibility rules (which settings matter when)

- when `MHPatternEnable == True`: enable MHPattern, MHPatternWidth, MHPatternHeight, MHPatternXOffset, MHPatternYOffset, MHPatternRotation, MHPatternStartOffset, MHPatternPhaseOffset, MHPatternXFreq, MHPatternYFreq, MHPatternXPhase, MHPatternYPhase
- when `MHPattern == 'Lissajous'`: enable MHPatternXFreq, MHPatternYFreq, MHPatternXPhase, MHPatternYPhase

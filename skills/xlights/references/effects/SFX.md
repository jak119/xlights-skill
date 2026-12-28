# SFX effect

XML: `<Effect name="SFX" .../>`. Settings go in `<EffectDB>`; colours in `<ColorPalettes>`.

## Settings

| Key | Type | Default | Range / options | Notes |
|---|---|---|---|---|
| `E_CHOICE_SFX_Pattern` | enum | Steady | Steady, Wave, Chase, Shot, Leapfrog, Cross, Bloom, Dance, Finale, Shape | What the heads do together. Steady holds every head at Level (or swells between Low Level and Level); Wave rolls crests along the heads; Chase gives each head a turn; Shot fires short bursts, on the timing marks when a track is chosen; Bloom opens from the middle outwards; Dance moves each head on its own; Finale builds everything to full. Shape plays a curve you draw: every head in turn, or all together. Leapfrog hands a burst from head to head, each one firing as the last one's water lands; Cycles is the number of leaps, or one sets off on each mark of the timing track. Cross leans neighbouring heads at each other so their arcs cross, and pulses them in opposite turns; Cycles is the number of pulses. Low Level above 0 keeps both arcs up, and Low Level equal to Level holds them crossed. |
| `E_SLIDER_SFX_MaxLevel` | int | 100 | 0 .. 100 | [VC: `E_VALUECURVE_SFX_MaxLevel`] The high level, as a percentage of each head's full output (a fountain's maximum height, a flame's full fire). A machine that is only on or off runs while the pattern is in its upper half. |
| `E_SLIDER_SFX_MinLevel` | int | 0 | 0 .. 100 | The low level the pattern falls back to. Above 0 the heads never fully stop. |
| `E_TEXTCTRL_SFX_Cycles` | float | 1.0 | 0.1 .. 50 (raw 1 .. 500, divisor 10) | [float text with 1 decimal(s) (e.g. 1.0)] Passes over the effect: laps of a wave or chase, swells of Steady, blooms, or the number of shots when no timing track is chosen. |
| `E_TEXTCTRL_SFX_Waves` | float | 1.0 | 0.1 .. 10 (raw 1 .. 100, divisor 10) | [float text with 1 decimal(s) (e.g. 1.0)] Wave: how many crests lie across the heads at once. |
| `E_CHOICE_SFX_Direction` | enum | Forward | Forward, Reverse, Bounce, From Center, From Edges | Which way a wave, chase or in-turn shot travels across the heads. |
| `E_SLIDER_SFX_Overlap` | int | 0 | 0 .. 95 | Chase: how far each head's turn runs into the next one's, as a percentage. 0 is one head at a time. |
| `E_SPINCTRL_SFX_StartAt` | int | 1 | 1 .. 512 | The head a chase, wave or in-turn shot starts from, counted along the heads taking part from the end the pattern sets off from (the last head when Direction is Reverse). |
| `E_CHOICE_SFX_ShotOrder` | enum | All | All, Alternate, In Turn, Random | Shot: which heads fire on each shot. All together, odd then even, one after another, or one picked at random. |
| `E_SLIDER_SFX_ShotMs` | int | 300 | 50 .. 5000 | Shot: how long each shot lasts. A machine's own minimum and maximum run times still apply. |
| `E_CHECKBOX_SFX_MarkHold` | bool | 0 |  | Shot on a timing track: each shot lasts as long as its timing mark (a word or phrase) instead of the Shot Length. |
| `E_CHECKBOX_SFX_LeapLand` | bool | 1 |  | Leapfrog: each head fires at the height that lands its water on the next head of its model, in place of the level. Heads that cannot reach it (aimed straight up, or too far apart) use the level. |
| `E_SLIDER_SFX_CrossLean` | int | 50 | 0 .. 100 | Cross: how far neighbouring heads lean at each other, as a percentage of each head's tilt (or pan) range, when Aim is Fixed. A moving Aim replaces it. |
| `E_SLIDER_SFX_Shape` | int | 100 | 0 .. 100 | [VC: `E_VALUECURVE_SFX_Shape`] Shape: the level over one head's turn (In Turn) or over one pass (Together), drawn as this setting's value curve. 0 is Low Level and 100 is Level. The curve runs over the turn, not over the effect. |
| `E_CHOICE_SFX_ShapeMode` | enum | In Turn | In Turn, Together | Shape: each head plays the curve as its turn of a chase (with Overlap the turns run into each other), or every head plays it together once per cycle. |
| `E_CHOICE_SFX_BetweenTurns` | enum | Off | Off, Hold Level, Hold Colour, Hold Both | Shape in turn: what a head does after its turn until its next one. Off and dark, hold the level its turn ended on, hold its light colour, or both. |
| `E_CHOICE_SFX_TimingTrack` | enum |  | (dynamic: timingTracks) | Shot fires on this track's marks, and Chase and Shape in turn step on them, in place of Cycles. |
| `E_CHOICE_SFX_Audio` | enum | Off | Off, Level, Low, Mid, High, Note Range, Spectrum, Notes, Strongest Note, Onsets | Lets the sequence's audio drive the pattern. Level scales every head by the loudness; Low, Mid and High by the loudness of that part of the spectrum only (Low follows a kick drum and ignores vocals); Note Range by the notes between Lowest Note and Highest Note; Spectrum gives each head its own band, lows at the first head; Notes spreads the note range across the heads and lifts a head only while its notes are among the strongest sounding, so a melody plays across them; Strongest Note lifts only the one head whose notes are strongest; Onsets fires Shot, Chase, Leapfrog and Shape on the beats it finds when no timing track is chosen. The level is spread between the quiet and loud parts of the effect's stretch of the song. The audio is read ahead by each head's delay, so the output peaks on the sound. |
| `E_SLIDER_SFX_AudioGain` | int | 100 | 0 .. 400 | Scales the audio level before it sets the heads. |
| `E_SLIDER_SFX_AudioRise` | int | 0 | 0 .. 2000 | How quickly the level follows the audio up. 0 is at once. |
| `E_SLIDER_SFX_AudioFall` | int | 300 | 0 .. 5000 | How slowly the level falls after the audio does, so pumps and valves are not asked to chatter. |
| `E_SLIDER_SFX_AudioSensitivity` | int | 50 | 0 .. 100 | Onsets: higher finds smaller jumps in the level. |
| `E_SLIDER_SFX_NoteLow` | int | 48 | 0 .. 127 | The bottom of the note range, as a MIDI note number (48 is the C below middle C, 60 middle C). Used by Note Range, Notes, Strongest Note and the Follow Pitch lights. |
| `E_SLIDER_SFX_NoteHigh` | int | 84 | 0 .. 127 | The top of the note range, as a MIDI note number (84 is two octaves above middle C). |
| `E_CHECKBOX_SFX_HitOnTime` | bool | 1 |  | Sends each command early by the head's own delay (pump rise, ignition) so the output peaks on the beat rather than starting on it. |
| `E_CHOICE_SFX_TurnsBy` | enum | Head | Head, Model, Group Member | What takes a turn in the pattern. Head: every head on its own. Model: all the heads of a model together, so a chase goes from one fountain to the next. Group Member: everything in a member of the group together, so a group inside the group moves as one. Order places them by the middle of their heads, and Heads, Start At, Direction and the Per Head lights then count them rather than single heads. On a single model, Model and Group Member run all its heads together. |
| `E_CHOICE_SFX_Order` | enum | Group Order | Group Order, Left To Right, Bottom To Top, Front To Back, Around, From Centre | The order the heads take their places in the pattern: the order of the model or group, or by where the heads are in the layout. Around goes round the middle of the heads (a ring, with a centre jet first), From Centre outwards from it. Start At and Direction then count along that order. |
| `E_CHECKBOX_SFX_LevelTogether` | bool | 0 |  | Heads that line up across the Order share one turn, so a chase crosses the layout as a straight line, like a curtain: whole rows of a grid, or both sides of a ring at once. Heads within 5% of the layout's radius count as level, as models placed by hand never line up exactly. Heads, Start At and Direction then count these rows rather than single heads. Not used with Group Order. |
| `E_CHOICE_SFX_Heads` | enum | All | All, Odd, Even, Every Nth, Range | Which heads take part. The others are left alone for another layer. |
| `E_SPINCTRL_SFX_HeadsNth` | int | 2 | 2 .. 64 | Heads = Every Nth: the first head and every Nth after it. |
| `E_SPINCTRL_SFX_HeadsFirst` | int | 1 | 1 .. 512 | Heads = Range: the first head taking part. |
| `E_SPINCTRL_SFX_HeadsLast` | int | 0 | 0 .. 512 | Heads = Range: the last head taking part. 0 is the last head there is. |
| `E_CHOICE_SFX_Lights` | enum | Per Head | Per Head, Follow Level, Flash On Hit, Colour Timeline, Follow Pitch, Off | What heads with lights show; they go dark with the jet. Per Head spreads the palette across the heads; Follow Level blends from the first palette colour at a low jet to the last at the top; Flash On Hit jumps to full as each jet starts, then settles; Colour Timeline runs through the palette over each head's turn; Follow Pitch takes the colour from the strongest note in the audio between Lowest Note and Highest Note, low notes the first colour; Off leaves the lights for another layer. A light bar cell with no dimmer of its own then shows the level in white. |
| `E_SLIDER_SFX_Strobe` | int | 0 | 0 .. 30 | Flashes a second for heads with a strobe (a light bar's strobe or shutter channel), while they are on. 0 leaves the strobe open. A light bar's Max Flash Rate holds it down. Rapid flashing can trigger seizures in people with photosensitive epilepsy: 3 a second or fewer is the usual advice for an audience. |
| `E_CHECKBOX_SFX_StrobeFollows` | bool | 0 |  | The flashes speed up with the level, reaching the Strobe Rate at full. |
| `E_CHOICE_SFX_Aim` | enum | Fixed | Fixed, Sweep, Fan, Scissor, Circle | Motion of the heads that have pan or tilt channels, on top of the pattern. Fixed leaves them at the model's aim; Sweep swings them all together; Fan spreads them open from the middle and closes them again; Scissor swings neighbours opposite ways; Circle leans every head out and turns its pan round and back. A swing is on the tilt, or on the pan of a head with no tilt. |
| `E_TEXTCTRL_SFX_AimCycles` | float | 1.0 | 0.1 .. 50 (raw 1 .. 500, divisor 10) | [float text with 1 decimal(s) (e.g. 1.0)] Swings of the aim over the effect. |
| `E_SLIDER_SFX_AimRange` | int | 50 | 0 .. 100 | How much of each head's pan and tilt range a swing covers, as a percentage. |
| `E_CHECKBOX_SFX_RandomFire` | bool | 0 |  | Flame, cold spark and CO2 machines sit out Dance and random shots unless this is on, so nothing fires at a moment nobody chose. |

## Visibility rules (which settings matter when)

- when `SFX_Order != 'Group Order'`: enable SFX_LevelTogether
- when `SFX_Pattern in ['Wave']`: enable SFX_Waves
- when `SFX_Pattern in ['Chase', 'Shape']`: enable SFX_Overlap
- when `SFX_Pattern in ['Shot', 'Leapfrog']`: enable SFX_ShotMs
- when `SFX_Pattern in ['Wave', 'Chase', 'Shot', 'Bloom', 'Shape', 'Leapfrog']`: enable SFX_Direction, SFX_StartAt
- when `SFX_Pattern in ['Shot', 'Chase', 'Shape', 'Leapfrog']`: enable SFX_TimingTrack
- when `SFX_Heads in ['Every Nth']`: enable SFX_HeadsNth
- when `SFX_Heads in ['Range']`: enable SFX_HeadsFirst, SFX_HeadsLast
- when `SFX_Pattern in ['Shape']`: enable SFX_Shape, SFX_ShapeMode, SFX_BetweenTurns
- when `SFX_Aim in ['Sweep', 'Fan', 'Scissor', 'Circle']`: enable SFX_AimCycles, SFX_AimRange
- when `SFX_Pattern in ['Shot']`: enable SFX_ShotOrder
- when `SFX_Pattern in ['Leapfrog']`: enable SFX_LeapLand
- when `SFX_Pattern in ['Cross']`: enable SFX_CrossLean
- when `SFX_Audio in ['Level', 'Low', 'Mid', 'High', 'Note Range', 'Spectrum', 'Notes', 'Strongest Note']`: enable SFX_AudioGain, SFX_AudioRise, SFX_AudioFall
- when `SFX_Audio in ['Onsets']`: enable SFX_AudioSensitivity

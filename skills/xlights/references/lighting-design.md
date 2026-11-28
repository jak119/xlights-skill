# Lighting design: intention, hierarchy, and context

Use this guide to explain **why** a look might work, not to impose a single definition of good taste.
It applies to musical shows, looping animations, and permanent architectural pixels. Colour, brightness,
motion, and density interact: a restrained palette can still feel chaotic if everything moves at once.
These are design starting points, not guarantees; preview and adjust on the actual display.

## Start with the situation

Ask or observe what is available: the intended mood and occasion, primary viewing position and distance,
important architectural features or props, existing lighting, surrounding darkness, and any brightness,
neighbour, wildlife, or schedule constraints. Do not assume a preview shows the real sightlines or
surface colours. If the user wants a particular style, prioritize it over generic advice.

Agree on a few review criteria before sequencing: for example, a visible entryway, a quiet ambient look,
and limited spill into a neighbour's window. These goals may compete; ask which matters most if they
cannot all be met. Required safety lighting and electrical limits are constraints, not aesthetic targets.

Decide what should draw attention first (a door, tree, singing face, or whole-house sweep), what supports
it, and what can stay quiet or dark. A focal area needs contrast with its surroundings; making every
element equally bright and active leaves the eye nowhere to settle. Stillness and darkness are useful
design choices, not necessarily omissions.

## Build a visual hierarchy

1. **Base:** a cohesive, usually less prominent colour or slow texture that establishes the mood.
2. **Feature:** a limited area, movement, or colour contrast that guides the eye to the main subject.
3. **Accent:** occasional brighter, faster, or contrasting moments that mark a phrase or event.

This is a way to plan roles, not a requirement for three xLights layers. For a musical show, let the
hierarchy change with phrases: a quiet verse creates room for a chorus to expand. For an all-evening
animation, keep the base comfortable to watch and use subtler, less frequent changes. A full-display
look can be the feature when the user wants one; contrast it with what comes before or after.

## Colour and white light

- **Colour relationships are tools, not rules.** Similar hues can unify a scene; contrasting hues can
  separate a feature from its background. Start with a dominant colour and one or two supporting or
  accent colours, then add complexity if it serves the design. Contrast in brightness, motion, and
  spacing also matters, especially where two hues look similarly bright from the street.
- **Warm and cool are relative visual descriptions.** Amber and warm white can suggest a welcoming or
  traditional feel; blue and cool white can suggest winter or a crisp modern look. Associations vary by
  person and context, so ask rather than treating them as universal emotional effects.
- **White-light colour temperature** is the apparent warmth or coolness of a near-white light, expressed
  as correlated colour temperature (CCT) in kelvin (K), not the fixture's physical heat or brightness.
  Rough starting points for white fixtures are 2700–3000 K warm white, 3500–4000 K neutral white, and
  5000 K and above cool/daylight white; labels and boundaries vary. Mix white temperatures deliberately:
  similar whites can unify architecture, while a cool accent against a warm base can create separation.
- **RGB white is not a calibrated Kelvin value.** A hex colour or RGB mix does not guarantee a particular
  CCT or how faithfully objects' colours appear. RGBW fixtures and dedicated white LEDs also vary; use
  manufacturer specifications and real-world comparison if an actual white temperature matters. For
  saturated colours, describe hue rather than assigning a Kelvin value.
- **Surface and source matter.** Light on pale siding, dark brick, or foliage can look different because
  surfaces reflect different amounts and colours of light. Direct-view pixels are seen as points of light;
  uplights or washes also colour the surfaces they illuminate. Preview the intended materials and the
  actual pixels at night before assuming a palette will translate. See `color-and-leds.md` for testing.

## Space, motion, and comfort

- **Compose for the viewer.** Use the layout's geometry: symmetry for a settled look, an intentional
  asymmetry for emphasis, or a sweep to connect separate props. Check the overall silhouette and focal
  point from the normal viewing distance, not just close up or in the preview.
- **Control density and rhythm.** Competing fast effects can obscure the intended focal point. Contrast a
  moving feature with a quieter base, repeat a motif for coherence, and reserve abrupt changes for a
  reason. A slow effect is not automatically better; match its pace to the user's goal.
- **Protect the surroundings.** Direct-view glare, light spilling into windows or traffic, prolonged
  flashing, energy use, and effects on wildlife can matter as much as the preview. Use lower output,
  direction, timing, or dark intervals where appropriate; keep required pathway/security illumination
  separate from decorative effects. Avoid prolonged rapid flashing; follow local requirements and the
  user's safety constraints rather than claiming a particular flash rate is universally safe.

## Worked starting points

| Goal | Design choice | Why / what to check |
|---|---|---|
| Quiet everyday facade | A warm-white base on selected outlines; a slower, dimmer accent on one feature | Consistent white and a clear focal point can feel cohesive. Check for glare and whether whites match existing fixtures. |
| Icy musical chorus | Cool blue base, a brighter cool-white feature, occasional white accents on phrase peaks | Cool tones establish a theme; brightness and timing distinguish the lead. Check that the feature reads from the street and that white output is within the show's power limits. |
| Halloween ambient loop | Slow orange base, restrained purple feature, dark gaps or sparse texture | Hue and spacing provide contrast without every prop competing. Check that orange is not yellow on the real pixels and that the loop seam is acceptable. |

## Review with the user

Treat design as an iterative loop: sketch the intended roles and constraints, build a draft using the
actual layout, validate and render, review, then revise. Keep the layout, sequence, and rendered output
in sync; a layout change or sequence edit calls for another render and review. Compare a calmer and a
brighter alternative when that helps the user choose.

In the preview, then on the actual display at night with permission, check: Is the intended focal point
obvious? Are supporting areas competing with it? Do adjacent sections or the loop transition as intended?
Are white and colours consistent across different props and materials? Is the result comfortable from the
street and nearby homes? Tune one variable at a time; explain the tradeoff and let the user's preference
decide. Render after edits before judging playback.

Validation checks sequence structure, not aesthetic quality, electrical capacity, glare, or illumination
levels. The xLights preview and rendered sequence are not photometric measurements. Where a design must
meet an illumination or safety requirement, use suitable measurements or qualified assessment rather
than treating a pleasing preview as proof.

## Further reading

These articles informed the colour-temperature, palette, and context starting points above; their style
and mood recommendations are subjective and are not measurements of a particular display:

- [SoHo Trimlight: Outdoor Lighting Color Temperature Guide](https://www.sohotrimlight.com/blog/outdoor-lighting-color-temperature-guide-explained/)
- [True Shine Lighting: Color Theory for Outdoor and Holiday Lighting](https://www.trueshinelighting.com/blog/color-theory-for-outdoor-and-holiday-lighting)
- [PacLights: Colored Lights for Outside](https://www.paclights.com/explore/colored-lights-for-outside-the-science-behind-in-lighting-design/)

The iterative concept–technical verification–visualization–revision process is adapted from Wojnicki,
Sędziwy and Kotulski, [*Outdoor Lighting Design Process Optimization*](https://pdfs.semanticscholar.org/4d22/af6120c2150bcb26a23ee4fcfc268df1a2ee.pdf).
It describes a prototype for outdoor lighting design, not an xLights feature or proof of a show's
performance.

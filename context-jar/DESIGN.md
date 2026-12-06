---
name: Context Jar
description: A market stall that sells tokens by weight; one glass jar holds 1,000,000 of them.
colors:
  wall: "#F39A0B"
  counter: "#0F4A3A"
  counter-edge: "#0A3529"
  red: "#C8351B"
  red-deep: "#8E1F0E"
  ink: "#2B1D16"
  cream: "#FFF4DA"
  burlap: "#D8B36C"
  burlap-dark: "#A8843F"
  burlap-light: "#E7C98A"
  enamel: "#1F3C88"
  gasket: "#FF6A1A"
  faint: "#7A6652"
  grain-tweet: "#FFF4DA"
  grain-email: "#A8C545"
  grain-meeting: "#2B1D16"
  grain-gatsby: "#7A1F4B"
  grain-war-and-peace: "#D4421E"
  grain-bible: "#FFD84A"
  grain-bible-under: "#B8741A"
  grain-linux: "#FF8A7A"
typography:
  sign:
    fontFamily: "Yellowtail, 'Brush Script MT', cursive"
    fontSize: "46px"
    fontWeight: 400
  sign-wide:
    fontFamily: "Yellowtail, 'Brush Script MT', cursive"
    fontSize: "62px"
    fontWeight: 400
  receipt-total:
    fontFamily: "'Caveat Brush', 'Marker Felt', 'Comic Sans MS', cursive"
    fontSize: "27px"
    fontWeight: 400
  tag:
    fontFamily: "'Caveat Brush', 'Marker Felt', 'Comic Sans MS', cursive"
    fontSize: "19px"
    fontWeight: 400
  ticket-amount:
    fontFamily: "'Caveat Brush', 'Marker Felt', 'Comic Sans MS', cursive"
    fontSize: "17px"
    fontWeight: 400
  caption:
    fontFamily: "'Caveat Brush', 'Marker Felt', 'Comic Sans MS', cursive"
    fontSize: "15px"
    fontWeight: 400
  ticket-name:
    fontFamily: "'Caveat Brush', 'Marker Felt', 'Comic Sans MS', cursive"
    fontSize: "13.5px"
    fontWeight: 400
  receipt-line:
    fontFamily: "'Caveat Brush', 'Marker Felt', 'Comic Sans MS', cursive"
    fontSize: "12.5px"
    fontWeight: 400
rounded:
  ticket: "2.5px"
  tag: "6px"
  target: "8px"
  lid: "9px"
components:
  enamel-tag:
    backgroundColor: "{colors.cream}"
    textColor: "{colors.counter}"
    typography: "{typography.tag}"
    rounded: "{rounded.tag}"
    width: "110px"
    height: "44px"
  ticket:
    backgroundColor: "{colors.cream}"
    textColor: "{colors.ink}"
    typography: "{typography.ticket-name}"
    rounded: "{rounded.ticket}"
    width: "46px"
    height: "39px"
  ticket-active:
    backgroundColor: "{colors.red}"
    textColor: "{colors.cream}"
    typography: "{typography.ticket-name}"
    rounded: "{rounded.ticket}"
  receipt:
    backgroundColor: "{colors.cream}"
    textColor: "{colors.ink}"
    typography: "{typography.receipt-line}"
    width: "104px"
  sound-pin:
    textColor: "{colors.cream}"
    size: "44px"
---

# Design System: Context Jar

This file records the system as built in `index.html`. Every value below was read from that file or from rendered captures of it. All sizes are design units: the stall is drawn on one canvas and the whole drawing is scaled to the viewport (see Layout), so "19px" means 19 units before scaling.

## Overview

**Creative North Star: "Dry Goods"**

The page is a market stall that sells tokens by weight. A glass jar stands on a bottle-green counter in front of a marigold wall, under a red fascia with a scalloped valance. Seven burlap sacks carry hand-lettered price tickets. A scale hangs beside the jar with a paper receipt under it. Nothing is charted: quantities are shown by pouring grains into the jar, by the needle, and by the receipt.

The surface is one fixed viewport with no scrolling. Almost everything is drawn on a 2D canvas with flat fills; the DOM holds only transparent buttons placed over the drawn controls, a visually hidden heading and description, and a live region. There are two faces: a brush script for the sign and a marker hand for every other word. There are no gradients, no blur and no photographs.

**Key Characteristics:**
- One scene, one canvas, flat fills only.
- The jar is the largest object on screen in both layouts.
- Every label is lettering on a physical object: the fascia, a ticket, a tag, the dial, the receipt.
- Each item has its own grain colour; the layers in the jar are the record of what was poured.
- Every input answers with motion, a synthesized sound and, where supported, a vibration.

## Colors

Warm, saturated stall colours on large flat fields, with cream for anything made of paper or enamel and dark brown ink for lettering.

### Primary
- **Marigold wall** (`wall`): the background of the scene and of the page body. The largest field.
- **Paprika red** (`red`): the fascia and every second scallop, the scale needle, ticket amounts, the receipt total, the "spilled" receipt line, an active ticket's fill, the text selection background and the browser theme colour.
- **Deep red** (`red-deep`): the 2-unit drop shade behind the sign lettering and the "one grain = one tweet" note on the wall.

### Secondary
- **Bottle-green counter** (`counter`): the counter slab, the scale's rim, tag lettering and tag rivets.
- **Counter edge** (`counter-edge`): the 5-unit lip along the counter's top, the jar's contact shadow, the underside of each tag.

### Tertiary
- **Enamel blue** (`enamel`): the scoop's handle and outline only.
- **Gasket orange** (`gasket`): the seal band under the jar lid only.
- **Burlap** (`burlap`, `burlap-dark`, `burlap-light`): sack bodies, sack outline and rim, rim highlight. The tamping plate and its rod reuse `burlap` and `burlap-dark`.

### Neutral
- **Cream** (`cream`): sign lettering, the scallops between the red ones, tags, tickets, the dial face, the receipt, the scoop bowl, the sound pin, the focus outline.
- **Ink** (`ink`): lettering on cream, dial ticks and hub, the scale's hanging line, ticket sticks, body text colour, the outer focus ring. At 50% alpha it is the outline dot drawn behind every moving grain.
- **Faint** (`faint`): the "≈ varies by model" footnote on the receipt only.
- **Glass**: not a token. The jar body is `rgba(255,233,176,.42)` with a white outline at 90% alpha and three white highlight bars at 45%, 35% and 25% alpha; the lid band is `rgba(255,233,176,.5)` with a white outline.

### Grain colours

| Item | Token | Grain (from the direction) |
|---|---|---|
| tweet | `grain-tweet` | rice |
| email | `grain-email` | pistachio |
| meeting | `grain-meeting` | peppercorn |
| Gatsby | `grain-gatsby` | sumac |
| War & Peace | `grain-war-and-peace` | paprika |
| Bible | `grain-bible` | gold |
| Linux | `grain-linux` | pink pepper |

`grain-tweet` has the same value as `cream`, and `grain-meeting` the same value as `ink`.

Each grain colour is drawn in four shades chosen per cell by a fixed hash: the base, the base mixed 16% toward white, 16% toward black and 8% toward black. The Bible uses 24% and 12% instead of 16% and 8%.

**Under-layer.** Settled grains are circles, so gaps would show the glass between them. A second, one-pixel-per-cell layer is drawn beneath the pile in the item's under colour: the base mixed 34% toward black. The Bible is the one exception and uses the explicit `grain-bible-under`.

**Tamped grains.** After tamping, grains are drawn as small rectangles (1.2 by 0.84 cells) in four darker shades of the same item colour: the base mixed 10%, 16%, 21% or 26% toward black.

### Named Rules
**The One Colour Per Item Rule.** An item's colour appears on its sack mound, in the scoop while it pours, in its falling grains and in its layer in the jar. No other meaning is attached to these seven colours.

**The Red Means Reading Rule.** On cream surfaces, red marks the number to read: ticket amounts, the receipt total, the "spilled" line. A ticket filled red is the item pouring now.

## Typography

**Sign face:** Yellowtail (fallback 'Brush Script MT', cursive). Self-hosted, `fonts/yellowtail-latin.woff2`.
**Hand face:** Caveat Brush (fallback 'Marker Felt', 'Comic Sans MS', cursive). Self-hosted, `fonts/caveat-brush-latin.woff2`.

**Character:** a sign-painter's script for the name and a marker hand for everything a stallholder would write. Each face has one weight (400). Both load with `font-display: swap`; the fascia is repainted once they are ready.

### Hierarchy

| Role | Face | Portrait | 16:9 | Where |
|---|---|---|---|---|
| Sign | Yellowtail | 46 | 62 | "Context Jar" on the fascia, cream with a `red-deep` drop shade offset 2 units |
| Wall note | Yellowtail | not drawn | 46 | "one grain = one tweet" in `red-deep` on the wall |
| Fascia caption | Caveat Brush | 15 | 18 | "1,000,000 tokens" / "sold by weight", right-aligned, cream |
| Receipt total | Caveat Brush | 27 | 27 | the running token count, red |
| Receipt prompt | Caveat Brush | 25 | 25 | "Tap a sack", shown while nothing has been poured |
| Tag label | Caveat Brush | 19 | 19 | Tamp down, Tip out, Copy my jar |
| Ticket amount | Caveat Brush | 17 | 17 × 1.2 | 70, 250, 12K ... or "stop" |
| Ticket name | Caveat Brush | 13.5 (11.5 on two lines) | × 1.2 | item name; shrinks to fit 40 units |
| Receipt line | Caveat Brush | 12.5 | 12.5 | item and amount rows, "of 1,000,000 tokens" |
| Dial and footnote | Caveat Brush | 11 and 10 | 11 and 10 | dial numerals, "tokens", "≈ varies by model" |

Jar, scoop, scale and receipt sizes are further multiplied by the jar scale (see Layout). Text that might overflow its object is scaled down to fit a maximum width; it never wraps.

### Named Rules
**The Two Hands Rule.** Yellowtail is used for the sign and one wall note. Every other word is Caveat Brush. No third face.

**The Written On Something Rule.** All visible text sits on a drawn object or the wall. There is no floating interface text.

## Layout

One fixed, non-scrolling viewport. The scene is drawn in design units and scaled uniformly; the fascia, wall and counter extend to the full width.

- **Switch:** the 16:9 layout is used when width / height is 1.15 or more; otherwise the portrait layout.
- **Portrait reference:** 390 by 764 units. Scale = min(width / 390, height / 764).
- **16:9 reference:** 1240 by 720 units. Scale = min(height / 720, width / 1240).
- **Fascia:** 86 units tall in both, with a valance of 13-unit-radius scallops at a 26-unit pitch, alternating red and cream.
- **Canvas resolution:** device pixel ratio up to 3, reduced so the backing store stays under 6 million pixels.

### Portrait (phone)
Top to bottom: fascia with the sign at left, caption and sound pin at right; the jar on the wall with the scale and receipt at its right shoulder; the counter; a row of three tags; a row of seven sacks with tickets along the bottom edge.
- Content column is 390 units wide, centred.
- Sacks at a 53-unit pitch; sack height adapts to the viewport (54 to 112 units).
- Tags at a 119-unit pitch, 110 by 44 each.
- The jar scale adapts to the height left over: 0.5 to 1.

### 16:9
Left to right along the counter: seven sacks, the jar, then the scale and receipt; the three tags sit on the counter at the far right. The "one grain = one tweet" note is written on the wall above the sacks.
- Sacks at a 70-unit pitch, drawn at 1.2 times portrait size, height 100.
- Jar scale 0.8 to 1.15.
- The scale hangs 26 units further from the jar than in portrait.

In both layouts the jar's base sits 12 units below the counter's top edge, so it stands on the counter rather than against the wall.

## Elevation & Depth

Flat. Depth comes from overlap and from three literal devices, none of them blurred:
- **Contact shadow:** a `counter-edge` ellipse on the counter under the jar. It narrows while the jar is lifted to tip out.
- **Tag thickness:** each tag has a `counter-edge` copy 3 units below it; pressing sinks the face by up to 3 units onto it.
- **Sign shade:** the sign lettering has a `red-deep` copy offset 2 units right and down.

Transparency is used only for glass (the jar body, lid and highlights), for the 50% ink outline dot behind moving grains, and for spilled grains fading to 45% before they are removed.

### Named Rules
**The No Blur Rule.** No blurred shadows, glows or gradients anywhere on the canvas.

## Shapes

- **Jar:** a tall rounded rectangle, 232 by 428 units, shoulders and base rounded by about 28; a 3.5-unit white outline; a lid band (208 by 22, radius 9) and a gasket strip (196 by 7) above it. The inside floor has rounded corners 10 cells deep, so the first grains settle into a curved base.
- **Paper and enamel:** small radii. Tickets 2.5, tags 6. The receipt has square top corners and a zigzag torn bottom edge (13 teeth, 8 units wide, 6 deep).
- **Burlap:** sacks are soft-sided quadratic curves with an elliptical rolled rim, 46 units wide.
- **Round things:** the dial (radius 54), valance scallops (13), grains.
- **Lines:** ink sticks 1.5 units; the scale hangs on a dashed ink line (2.5 units, 3 on / 3 off); the receipt rule is dashed (1.2 units, 4 on / 3 off).
- **Tilt:** tickets lean by a fixed per-sack angle of up to about 2.6 degrees; the receipt is rotated 0.035 rad.
- **Interactive targets:** the transparent DOM buttons have an 8-unit radius, which shapes the focus ring.

## Components

All components are drawn on the canvas. Controls have a transparent DOM `<button>` of the same size on top.

### Jar
The measure. Grains settle in an 89 by 161 cell grid as a sand pile: a grain rolls sideways while a neighbouring column is two or more cells lower, so pours form a cone that flattens as it spreads. The pile is kept on an offscreen canvas and only new grains are drawn each frame. When every cell is full the count reads exactly 1,000,000.

### Scoop
A cream bowl with an `enamel` outline (3 units) and handle, resting on the jar's rim at -28 degrees. While anything pours it tips to -48 degrees on a spring and its bowl is filled with the pouring item's colour.

### Hanging scale
- **Dial:** radius 54, `counter` rim 7 units wide, cream face, 21 ink ticks over a 270-degree sweep, numerals 0, 250K, 500K, 750K, 1M drawn over the needle so they stay readable, and the word "tokens" in the empty sector below the hub.
- **Needle:** a red tapered blade 41 units long with an ink hub (radius 5). It follows the count on an under-damped spring, so it overshoots and settles. Its travel is clamped to -3% and 104% of the sweep. While grains spill during a pour it trembles.
- **Receipt:** cream paper 104 units wide hanging under the dial. One row per poured item (count and name left, tokens right), then "tamped ×n" and, in red, "spilled", then a dashed rule, the red total, "of 1,000,000 tokens" and the faint footnote. The paper's length follows the row count on a spring (18 units per row). Empty state: the prompt "Tap a sack" in red.

### Sacks and tickets
The primary action. Each sack is a `burlap` body with a mound of its grain colour and 14 speckles, and a cream ticket on an ink stick above it showing the item name in ink and the amount in red.
- **Tap:** the ticket wobbles (rotation spring), the sack squashes vertically by up to about 8%, a short rising tone plays, the pour starts.
- **Active:** while that item is pouring, the ticket fills red with cream lettering.
- **Endless pour:** Linux pours until tapped again; while it pours its ticket's amount reads "stop".
- **Idle invitation:** before the first interaction, one ticket after another wobbles every 1.7 seconds. This stops at the first input and does not run under reduced motion.
- **Target:** the DOM button covers the sack and its ticket, 52 units wide (62 in 16:9).

### Enamel tags
Three cream plates, 110 by 44, radius 6, with a `counter` rivet dot at each end and a `counter` label: Tamp down, Tip out, Copy my jar.
- **Press:** the face sinks up to 3 units and springs back.
- **Dimmed:** label and rivets drop to 32% alpha when the action has nothing to act on (Tamp down with an empty jar; Tip out with an empty jar and nothing spilled) and on Tamp down and Tip out while a tamp or tip-out is running; Copy my jar stays live. A dimmed tag's button carries `aria-disabled="true"`. Pressing a dimmed tag plays a short falling tone.
- **Copied:** after a successful copy the third tag reads "Copied!" for 1.6 seconds.

### Sound pin
A cream speaker drawn on the fascia, 44 by 44 target. Two arcs when sound is on, a cross when muted. Strokes are 2.2 units with round caps.

### Motion grammar
Everything has weight. Position changes use damped springs or gravity, not timed easings; the one exception is the jar's tip-out rotation, which uses a cubic ease in and out.

| Part | Spring (stiffness, damping) |
|---|---|
| Needle | 110, 12 (90, 19 under reduced motion) |
| Scoop tilt | 160, 16 |
| Receipt length | 140, 17 |
| Ticket wobble | 130, 7 |
| Sack squash | 260, 13 |
| Tag press | 300, 20 |

- **Pour:** an item of n grains takes min(6, 0.3 + n^0.62 / 55) seconds. Grains leave the scoop's lip, accelerate at 1500 units/s², drift toward a target column near the jar's centre, and settle. Moving grains are 1.5-unit dots in the item colour over a 2.1-unit ink dot at 50%. The endless pour runs at 2600 grains per second.
- **Spill:** when the jar is full, further grains hop from the top of the pile onto the rim, slide along the lid, tumble down the outside of the glass, bounce once or twice on the counter and scatter, rest, fade to 45% after 0.9 seconds and are removed after 1.5. They are admitted at a steady rate (about 300 a second, at most 1100 alive) so the overflow runs for the whole pour instead of one burst; on phones 70% go to the right. Every spilled grain is counted even when it is not drawn. A resize clears loose grains. Spilled tokens are counted on the receipt in red.
- **Tamp down:** pouring stops. A burlap plate on a rod drops from the fascia (0.3 s), squeezes the pile to 9% of its height (minimum 3 rows) over 0.32 s, then withdraws (finished at 1.15 s). The compacted layer keeps each item's share as horizontal bands of rectangular grains. On impact the scene shakes (amplitude 7, decaying quickly).
- **Tip out:** pouring stops. The jar lifts 30 units and turns upside down in 0.45 s, its contents fade over 0.4 s while a sample of up to 420 grains falls onto the counter, then the jar completes the turn and sets down at 1.5 s with a smaller shake (amplitude 3). Counts, tamps and spill are reset.
- **Idle:** the frame loop stops painting about 90 frames after the last movement and wakes on input, resize or tab return.
- **Reduced motion** (`prefers-reduced-motion: reduce`): grains are placed in the pile directly with no falling stream and spilled grains are counted but not drawn; the jar does not rotate or lift on tip-out and its contents fade instead; tamp and tip-out run 2.5 times faster; no screen shake; no idle invitation; the needle spring is more heavily damped; vibration is off.

### Sound and vibration
All sound is synthesized with the Web Audio API; there are no audio files. Audio starts on the first input and is suspended when the tab is hidden. The sound pin or the M key mutes and unmutes; unmuting plays a short confirmation tone.
- **Sack tap:** a short rising sine, pitched higher for each sack from left to right.
- **Pour:** looped white noise through a band-pass filter. Loudness follows how many grains landed in the frame; the filter's centre rises from 700 Hz to 3400 Hz as the jar fills. Very sparse pours add single triangle-wave ticks.
- **Spill:** the same noise through a 4200 Hz high-pass, following how many grains spilled.
- **Tamp:** a low two-part thud on impact. **Tip out:** a rising triangle sweep, then a softer thud on set-down.
- **Copy:** two rising tones. **Refused action** and **stopping the endless pour:** a short falling tone.
- **Vibration** (where supported): 8 ms on a sack tap; 10 ms when a pour ends, or 16-30-16 ms if anything spilled; 30-40-18 ms on tamp impact; 14 ms on set-down after tip-out; 12 ms on copy.

### Accessibility layer
- The canvas is `aria-hidden`. A visually hidden `h1` and paragraph name and describe the toy. A `noscript` line says the toy needs JavaScript.
- Eleven real `<button>` elements, transparent, are positioned over the drawn sacks, tags and sound pin and repositioned on resize. Each has an `aria-label` that states the action and, for sacks, the approximate token count.
- A visually hidden `role="status"` live region (`aria-live="polite"`) reports the count out of 1,000,000, what was poured and what spilled after each pour ends, after tamp and tip-out, and the copied line after a copy.
- **Keyboard:** 1 to 7 pour the items in sack order, T tamps, E tips out, C copies, M toggles sound. Keys with Ctrl, Alt or Meta held and auto-repeat are ignored.
- **Focus ring:** a 3px `cream` outline offset 2px, surrounded by a 7px `ink` ring, on the button's 8px-radius box. The two-tone ring stays visible on the wall, the counter and the fascia.
- Text selection and the tap highlight are disabled on the page; double-tap zoom is suppressed with `touch-action: manipulation`.

## Do's and Don'ts

### Do:
- **Do** draw every new object with flat fills from the tokens above and the same line weights (1.5 for sticks and outlines, 3 to 3.5 for the scoop and jar outlines).
- **Do** put any new words on a physical object in Caveat Brush, with the number to read in `red`.
- **Do** keep the jar the largest object in the viewport in both layouts.
- **Do** give every new control a real DOM button with an `aria-label`, a keyboard key, the two-tone focus ring, and an answer in motion and sound.
- **Do** move things with springs or gravity, and give each new motion a reduced-motion form.
- **Do** keep an item's grain colour identical on its sack, in the scoop, in flight and in the jar.

### Don't:
- **Don't** add a third typeface or use Yellowtail for anything but the sign and a wall note.
- **Don't** add blurred shadows, glows or gradients.
- **Don't** reuse the seven grain colours for anything that is not that item.
- **Don't** add audio files, images or libraries; the build has none.
- **Don't** show a quantity without the grains, the needle or the receipt carrying it.

## Assets & Provenance

- **`og.png`** (1200 by 630, link-preview image): a headless-Chrome capture of the built page itself, fast-forwarded to mid-pour, made on 2026-12-06. No image generation and no third-party imagery.
- **`fonts/yellowtail-latin.woff2`**: Yellowtail, Latin subset, licensed under the Apache License 2.0.
- **`fonts/caveat-brush-latin.woff2`**: Caveat Brush, Latin subset, licensed under the SIL Open Font License.
- No other raster or vector files ship. Every visual is drawn in code in `index.html`; every sound is synthesized there.

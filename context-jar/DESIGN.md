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

This file records the system as built in `index.html`. Every value below was read from that file or from rendered captures of it. All sizes are design units: the stall is drawn on two stacked canvases and the whole drawing is scaled to the viewport (see Layout), so "19px" means 19 units before scaling.

## Overview

**Creative North Star: "Dry Goods"**

The page is a market stall that sells tokens by weight. A glass jar stands on a bottle-green counter in front of a marigold wall, under a red fascia with a scalloped valance. Seven burlap sacks carry hand-lettered price tickets, and an enamel scoop fetches each pour from its sack. A scale hangs beside the jar with a paper receipt under it. Nothing is charted: quantities are shown by pouring grains into the jar, by the needle, and by the receipt. The jar is glass: knocked, it cracks, and it breaks on the fifth knock or when a cracked jar is filled too far.

The surface is one fixed viewport with no scrolling, drawn on two stacked canvases. The lower one is raw WebGL with no library: it lights the painted wall, counter and awning with an afternoon sun from the upper left, lays soft shadows under every object, and draws the glass jar, the grains as lit beads, the pour, the tamper, the dust, the spill and the mound it leaves on the counter. The upper one is 2D: the scale, the receipt, the chalk mark, the cracks in the glass, the tags, the sacks and tickets, the scoop, flying glass, the copy slip and the sound pin. The DOM holds only transparent buttons placed over the drawn controls and the jar, a visually hidden heading and description, and a live region.

When WebGL is unavailable or its context is lost, the same scene is drawn flat on the 2D canvas alone. There are two faces: a brush script for the sign and a marker hand for every other word. There are no photographs.

**Key Characteristics:**
- One scene, one light: a sun at the upper left, shadows falling right and down.
- A lit WebGL layer under a 2D layer of lettered objects, with a flat 2D fallback of the whole scene.
- The jar is the largest object on screen in both layouts.
- Every label is lettering on a physical object: the fascia, a ticket, a tag, the dial, the receipt, a chalk sticker.
- Each item has its own grain colour; the layers in the jar are the record of what was poured.
- Every input answers with motion, a synthesized sound and, where supported, a vibration.

## Colors

Warm, saturated stall colours on large fields, with cream for anything made of paper or enamel and dark brown ink for lettering. The tokens are the painted colours; the light brightens and darkens them on screen but does not replace them.

### Primary
- **Marigold wall** (`wall`): the background of the scene and of the page body. The largest field.
- **Paprika red** (`red`): the fascia and every second scallop, the scale needle and its dashed ghost, ticket amounts, the receipt total, the "spilled" receipt line, an active ticket's fill, the "won't fit" chalk sticker, the text selection background and the browser theme colour.
- **Deep red** (`red-deep`): the 2-unit drop shade behind the sign lettering and the "one grain = one tweet" note on the wall.

### Secondary
- **Bottle-green counter** (`counter`): the counter slab, the scale's rim, tag lettering and tag rivets.
- **Counter edge** (`counter-edge`): the 5-unit lip along the counter's top. In the flat fallback it is also the jar's contact shadow and the underside of each tag.

### Tertiary
- **Enamel blue** (`enamel`): the scoop's handle and outline, and the tamping plate and its rod. In WebGL the tamper is shaded from the same blue: lighter along its top edge and on the rod's left, darker underneath and at its rim.
- **Gasket orange** (`gasket`): the seal band under the jar lid only.
- **Burlap** (`burlap`, `burlap-dark`, `burlap-light`): sack bodies, sack outline, stitching and rim, rim highlight. The sack body carries a plain over-under weave and is shaded lighter on its left side and darker on its right and at its foot.

### Neutral
- **Cream** (`cream`): sign lettering, the scallops between the red ones, tags, tickets, the dial face, the receipt, the scoop bowl, the chalk line and its sticker, the copy slip, the sound pin, the focus outline, the burst at the point of impact when the jar breaks.
- **Ink** (`ink`): lettering on cream, dial ticks and hub, the scale's hanging line, ticket sticks, body text colour, the outer focus ring. In the flat fallback, at 50% alpha, it is the outline dot drawn behind every moving grain.
- **Faint** (`faint`): the "≈ varies by model" footnote on the receipt only.
- **Glass**: not a token. The jar body is clear: a warm tint, `rgb(255,240,194)`, is laid over the scene as light, 20% strong in the middle rising to 40% at the wall of the glass, while it hides only 9% to 18% of what is behind it. The outline is white and brighter on the sunlit side. Over the body sit white highlights: three vertical streaks (about 46%, 36% and 24% alpha), a bar along the base, a diagonal reflection at 15% that sways slowly, and a bright spot at the upper left shoulder. The lid band is a warm tint at 62% with a white outline. In the flat fallback the body is `rgba(255,233,176,.42)` with a white outline at 90% alpha, three white bars at 45%, 35% and 25%, and a lid band at 50%.
- **Broken glass**: not a token. A crack is a white line at 92% over a warm dark line, `rgba(74,38,4,.3)`, set 1.2 units right and down, so it reads on clear glass and on grain. A shard is a triangle of `rgba(255,240,200,.5)` with a white outline at 95%. Both are the same in the two renderers.
- **Shadow**: not a token. Every soft shadow is one warm near-black, `rgb(28,15,10)`, at 8% to 42% alpha (see Elevation & Depth).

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

**Lit grains.** In the jar each grain is a small bead in the item's base colour, shaded by the sun at the upper left with a small highlight and a darker rim. The beads sit on a staggered lattice: alternate rows are shifted sideways by 0.34 of a cell, each bead is nudged off its place by a fixed hash, and its radius varies between 0.54 and 0.66 of a cell. Brightness varies from bead to bead by a fixed hash. The top layer of the pile is 16% brighter, the pile is slightly brighter at the left than at the right, and it darkens close to the glass. Between beads the item's under colour shows: the base mixed 34% toward black. The Bible is the one exception and uses the explicit `grain-bible-under`. Falling, flying and spilled grains are the same bead, 3.6 to 3.7 units across; grains at rest in the mound on the counter are 4.2.

**Tamped grains.** After tamping, grains are the same beads on a lattice 1.5 times finer, in the base colour mixed 18% toward black, with a duller highlight and an under colour 20% darker.

**Flat fallback.** Without WebGL each grain colour is drawn in four flat shades chosen per cell by a fixed hash: the base, the base mixed 16% toward white, 16% toward black and 8% toward black (the Bible uses 24% and 12%). Settled grains are circles over a one-pixel-per-cell layer in the under colour. Tamped grains are small rectangles (1.2 by 0.84 cells) in the base mixed 10%, 16%, 21% or 26% toward black. Moving grains are 1.5-unit dots over a 2.1-unit ink dot at 50%; grains in the counter mound are 1.9-unit dots in the base colour.

**Sack heaps and the scoop's load.** These are drawn on the 2D layer and look the same in both renderers: beads 2.25 units in radius, each in one of the four shades by a fixed hash, with a darker rim and a white dot at 42% on its upper left, over a mound of the darkest shade.

### Named Rules
**The One Colour Per Item Rule.** An item's colour appears on its sack's heap, in the scoop while it carries and pours, in its falling and spilled grains and in its layer in the jar. No other meaning is attached to these seven colours.

**The Red Means Reading Rule.** On cream surfaces, red marks the number to read: ticket amounts, the receipt total, the "spilled" line. A ticket filled red is the item pouring now. A chalk sticker filled red says the pour will not fit.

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
| Chalk sticker | Caveat Brush | 16 | 16 | "+63K" in ink on cream, or "won't fit" in cream on red, on the jar |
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
- **Canvases:** the WebGL canvas (`#gl`) lies under the 2D canvas (`#c`); both fill the viewport and both are `aria-hidden`.
- **Canvas resolution:** device pixel ratio up to 3, reduced so the 2D backing store stays under 6 million pixels. The WebGL canvas is further limited to 4.5 million pixels.
- **Quality tiers:** frame time is measured while the scene is moving. If the average stays above 21 ms for about 90 frames, the WebGL canvas drops to 1.6 million pixels; if it is still slow after about 110 more frames, the scene switches to the flat 2D renderer. If the flat renderer is no faster, the limit is outside the page and full quality returns for good. A lost WebGL context, or a WebGL context that would run with a major performance caveat, also selects the flat renderer.

### Portrait (phone)
Top to bottom: fascia with the sign at left, caption and sound pin at right; the jar on the wall with the scale and receipt at its right shoulder; the counter; a row of three tags; a row of seven sacks with tickets along the bottom edge.
- Content column is 390 units wide, centred.
- Sacks at a 53-unit pitch; sack height adapts to the viewport (54 to 112 units). Every sack stands upright.
- Spilled grains may heap on the counter on both sides of the jar, to within 10 units of the viewport's edges.
- Tags at a 119-unit pitch, 110 by 44 each.
- The jar scale adapts to the height left over: 0.5 to 1.

### 16:9
Left to right along the counter: seven sacks, the jar, then the scale and receipt; the three tags sit on the counter at the far right. The "one grain = one tweet" note is written on the wall above the sacks.
- Sacks at a 70-unit pitch, drawn at 1.2 times portrait size, height 100. Each stands up to about 1 degree off upright, by a fixed per-sack angle.
- The heap of spilled grains on the left of the jar stops short of the last sack; on the right it may run to within 10 units of the viewport's edge.
- Jar scale 0.8 to 1.15.
- The scale hangs 26 units further from the jar than in portrait.

In both layouts the jar's base sits 12 units below the counter's top edge, so it stands on the counter rather than against the wall. Sacks differ a little from one another: each is up to 4% wider or narrower and up to 4.5% taller or shorter than the pattern, by a fixed per-sack amount.

## Elevation & Depth

Lit. One afternoon sun stands at the upper left of the scene, and depth comes from what that sun does: surfaces are brighter toward it, every object casts a soft shadow to the right and down, and the jar's contents colour the wall and counter beside it.

### The light
- **Sun:** the wall is about 20% brighter at the upper left than at the lower right; the fascia cloth and the counter follow the same gradient more gently. The counter is brighter at its lip and darker toward the bottom edge.
- **Awning shadow:** the valance casts a soft scalloped shadow on the wall, 11 units right and 27 below the scallops, with an edge about 16 units soft. It sways a few units, slowly. In the 16:9 layout a faint diagonal band of light crosses the wall.
- **Jar glow:** the wall behind the jar and the counter under it take a soft tint of the average colour of the grains in the jar. The tint strengthens as the jar fills and is absent when it is empty.
- **Overflow flash:** when the jar first overflows, a warm white flash blooms at the jar's mouth. On the glass it is a band about the rim, strongest at the mouth and gone some 200 units lower, with a little along the edge of the glass and a tenth of it over the rest. Five sparkles flare on the glass, and the rest of the scene dims by up to 32% for a moment. The same flash, weaker and shorter (it starts at 0.8 where the overflow starts at 1.8, and dies away at the same rate), with the sparkles and without the dimming, marks the moment the jar breaks.
- **Glass:** thickness shows as a brighter edge inside the outline; highlights are listed under Colors.

### Shadow Vocabulary
All shadows are rounded boxes in `rgb(28,15,10)` with a soft edge, drawn under the 2D layer.
- **Jar on the wall:** offset 14 right and 6 down, edge 20 units soft, 12% alpha.
- **Jar on the counter:** a contact shadow under the base, edge 5, 38% alpha. It narrows and fades while the jar is lifted to tip out. Both jar shadows are absent while a broken jar is gone and return as the new one comes down.
- **Tamper:** inside the jar, a band of shadow on the pile directly under the plate, 18 units deep, 34% at the plate.
- **Dial:** offset 5 and 7, edge 7, 30%. **Receipt:** offset 4 and 5, edge 6, 22%, following the paper's length. **Scoop:** a patch below and to the right of the bowl, edge 9, 14%; it travels with the scoop.
- **Counter mound:** one contact shadow under the heap on each side of the jar, as wide as the heap, edge 5, from 8% for a few grains up to 34%.
- **Tag:** offset 1 and 4, edge 4, 42%. As a tag lifts, its shadow moves further off, softens and lightens.
- **Sack:** a body shadow to its right, edge 9, 22%, and a contact shadow at its foot, edge 4, 40%.
- **Ticket:** offset 3 and 4, edge 4, 20%, moving off and softening when the ticket lifts.

### On the 2D layer
- **Sign shade:** the sign lettering has a `red-deep` copy offset 2 units right and down.
- **Enamel gloss:** each tag has a white gloss fading down from its top edge and a faint warm shade at its bottom edge.
- **Small highlights:** a white arc on the upper left of the dial's rim, a white bar on the scoop's handle, a white dot on the upper left of every bead in a sack's heap and in the scoop.

### Flat fallback
Without WebGL there is no lighting. Depth comes from overlap and three literal devices: a `counter-edge` ellipse on the counter under the jar, a `counter-edge` copy 3 units below each tag, and the sign shade. The tamper is flat `enamel` with a white bar at 30% along its top; the counter mound has no shadow.

Transparency is used for glass, for shadows and light, for the dimmed lettering of a disabled tag, for the chalk mark fading in and out, for loose grains fading before they are removed, and for the shards, burst and ring of a breaking jar as they fade.

### Named Rules
**The One Sun Rule.** All light comes from one afternoon sun at the upper left. Shadows are soft, fall to the right and down, and use one warm near-black. The only glow is light the scene itself makes: the jar's contents tinting the wall and counter, and the flash at the jar's mouth when it overflows or breaks. Light only brightens or darkens what is painted, so every surface keeps its palette colour. No second light, and no blur, glow or gradient added for decoration.

## Shapes

- **Jar:** a tall rounded rectangle, 232 by 428 units, shoulders and base rounded by about 28; a 3.5-unit white outline; a lid band (208 by 22, radius 9) and a gasket strip (196 by 7) above it. The inside floor has rounded corners 10 cells deep, so the first grains settle into a curved base.
- **Paper and enamel:** small radii. Tickets 2.5, tags 6, the chalk sticker 3, the copy slip 2, the scoop's handle and the tamping plate 4.5. The tamping plate is 208 by 16 on a rod 10 wide. The receipt has square top corners and a zigzag torn bottom edge (13 teeth, 8 units wide, 6 deep).
- **Burlap:** sacks are soft-sided quadratic curves with an elliptical rolled rim, 46 units wide, and two short soft folds that differ from sack to sack. The heap of grains sits inside the rim: the back of the rim is drawn behind it and the front over it.
- **Round things:** the dial (radius 54), valance scallops (13), grains.
- **Lines:** ink sticks 1.5 units; the scale hangs on a dashed ink line (2.5 units, 3 on / 3 off); the receipt rule is dashed (1.2 units, 4 on / 3 off); the chalk line is dashed with round caps (2.4 units, 8 on / 6 off); a crack is a jagged line of 6- to 17-unit segments with round caps and joins, 1.5 units wide over its 1.3-unit dark edge.
- **Broken glass:** shards are irregular triangles, 44 large and 86 small, with a 1.2-unit outline. The break is marked by a filled disc and a ring that grow from the point struck.
- **Tilt:** tickets lean by a fixed per-sack angle of up to about 3.3 degrees in 16:9 and 1.4 degrees in portrait, turning about the foot of the stick; the receipt is rotated 0.035 rad and the chalk sticker -0.045 rad.
- **Interactive targets:** the transparent DOM buttons have an 8-unit radius, which shapes the focus ring.

## Components

All components are drawn on one of the two canvases. Controls have a transparent DOM `<button>` of the same size on top. Hover behaviour answers a mouse pointer only.

### Jar
The measure. Grains settle in an 89 by 161 cell grid as a sand pile: a grain rolls sideways while a neighbouring column is two or more cells lower, so pours form a cone that flattens as it spreads. In WebGL the grid is read by the jar's shader and every cell is drawn as a lit bead behind the front of the glass; in the flat fallback the pile is kept on an offscreen canvas and only new grains are drawn each frame. When every cell is full the count reads exactly 1,000,000.

The jar is also a control: it can be knocked, by a tap or click on the glass or with the B key.
- **Knock:** the glass takes four knocks and breaks on the fifth. Each knock draws a star of cracks from the point struck (a knock from the keyboard lands at a random point on the glass): 4, 5, 6 and 7 arms at stages one to four, each arm about 9 to 20, 26 to 70, 52 to 120 and 80 to 165 units long; stages three and four add short side branches. Cracks already there run a little further as well: one of them at the second knock, two at the third, three at the fourth. Cracks are clipped to the jar and move with it.
- **Under load:** cracked glass holds less. With two cracks the jar breaks when it is 85% full, with three at 60%, with four at 35%. From 20 points below that limit it creaks while grains land: a crack runs further, a tick sounds and the glass twitches, every 0.22 seconds.
- **Tamping a cracked jar** adds the next stage of cracks at the level of the pressed layer. At four cracks it makes the cracks run further instead.
- **Break:** pouring stops, everything the jar held counts as spilled and joins the mound on the counter, the glass flies apart, and a new, clean jar is lowered from under the awning (timings under Motion grammar). The receipt keeps its item rows, moves what the jar held into the red "spilled" row, drops the "tamped" row, and its total starts again from 0. Until the next Tip out the copied line says "The jar broke." in place of how full the jar is.
- **Lasting:** cracks stay through Tamp down and Tip out. Only a break brings a new jar. Knocks are ignored while a tamp, a tip-out or a break is running.
- **Target:** the DOM button covers the glass, 224 by 428 units at the jar's scale.

### Scoop
A cream bowl with an `enamel` outline (3 units) and handle, resting on the jar's rim at -28 degrees. It is drawn over the sacks, because it travels to them.
- **Trip:** when a pour is waiting and the scoop is empty, it leaves the rim, swings to that item's sack on an arc that rises 46 units, noses down into the heap (to about -53 degrees for a pinch, -72 for a full scoop) and swings back. A trip takes 0.34 to 0.46 seconds depending on the distance, 46% of it on the way out; each leg eases from rest to rest. Nothing pours while the scoop is away.
- **Dig:** as the scoop reaches the sack, the sack squashes, its ticket wobbles, 2 to 6 grains hop off the heap and a soft puff sounds, all stronger for a bigger scoopful.
- **Load:** the scoopful is sized by the pour: a pinch for a tweet or an email, about two thirds full for a meeting, full from 400 grains up. It is drawn as beads of the item's colour, the same as the sack's heap, lying toward the nose, and it shrinks as it pours out.
- **Pouring:** back on the rim the scoop tips to -48 degrees on a spring and empties into the jar.
- **Several scoopfuls:** a pour of up to 1,200 grains is one scoopful. A bigger one is split into equal scoopfuls, one for every 3,800 grains or part of that, and never more than five: War & Peace takes three trips and the Bible four. The endless pour takes 3,400 grains a trip.
- **Turns:** when several items are waiting the scoop serves them in turn, one scoopful each. Repeated taps on one sack are fetched together.

### Hanging scale
- **Dial:** radius 54, `counter` rim 7 units wide, cream face, 21 ink ticks over a 270-degree sweep. The numerals 0, 250K, 500K, 750K, 1M sit inside the ticks, clear of them; "0" and "1M" are set 17 degrees inside the needle's rest and full-scale lines so the needle does not cover them at either end. Numerals are drawn over the needle so they stay readable. The word "tokens" sits in the empty sector below the hub.
- **Needle:** a red tapered blade 41 units long with an ink hub (radius 5). It follows the count on an under-damped spring, so it overshoots and settles. Its travel is clamped to -3% and 104% of the sweep. While grains spill during a pour it trembles.
- **Ghost needle:** while a sack is under the pointer, a dashed red outline of the blade (1.3 units, 3 on / 2.5 off) shows where the needle would end. If the item will not fit it points past full scale.
- **Receipt:** cream paper 104 units wide hanging under the dial. One row per poured item (count and name left, tokens right), then "tamped ×n" and, in red, "spilled", then a dashed rule, the red total, "of 1,000,000 tokens" and the faint footnote. The paper's length follows the row count on a spring (18 units per row). Empty state: the prompt "Tap a sack" in red.

### Chalk mark
A prediction drawn on the jar. A dashed cream line across the glass marks the level a sack would bring the pile to, with a small sticker at its right end: cream with "+63K" in ink when the item fits, red with "won't fit" in cream when it does not (the line then sits at the jar's mouth). It shows while a sack is under the pointer, and after a tap it stays until that pour's first grains are falling and 0.45 seconds more (never less than 0.52 seconds). It fades in and out quickly.

### Sacks and tickets
The primary action. Each sack is a woven `burlap` body holding a heap of its own grains, drawn as beads inside the rolled rim, and a cream ticket on an ink stick above it showing the item name in ink and the amount in red. No two sacks are quite the same size, and each has its own two folds.
- **Hover:** the ticket lifts 5 units, the sack leans toward the jar (up to about 4 degrees for the farthest sack) and stands 3% taller, four grains hop off its heap every 0.8 seconds, a soft tick plays, and the chalk mark and ghost needle appear.
- **Tap:** the sack squashes vertically by up to about 8%, the ticket hops and wobbles about the foot of its stick, a short rising tone plays, the chalk mark appears, and the scoop sets off for the sack (see Scoop).
- **Active:** while that item is pouring, the ticket fills red with cream lettering.
- **Endless pour:** Linux pours until tapped again; while it pours its ticket's amount reads "stop".
- **Idle invitation:** before the first interaction, one ticket after another wobbles every 1.7 seconds, starting once the intro has played. This stops at the first input and does not run under reduced motion.
- **Target:** the DOM button covers the sack and its ticket, 52 units wide (62 in 16:9).

### Enamel tags
Three cream plates, 110 by 44, radius 6, with a glossy face, a thin `counter` line inset 3 units, a `counter` rivet at each end and a `counter` label: Tamp down, Tip out, Copy my jar.
- **Hover:** the tag lifts 6.5 units and grows 4.5%, tilts toward the side the pointer is on (up to about 1.6 degrees), and a soft light follows the pointer across the enamel. A band of sheen crosses the face once, in 0.7 seconds, as the pointer arrives.
- **Press:** the face sinks 4 units below rest, or 7 units down from its lifted height, and squashes 13% in height. It goes down fast and firm and comes back up with a bounce; the sheen crosses again on release.
- **Gesture:** when the action is accepted, by pointer or key, the tag acts it out. Tamp down nods twice (8 units, 0.36 s). Tip out rocks (0.22 rad, dying away in under a second). Copy my jar stamps down (6 units, 16% squash) and throws a small paper slip up and to the right, which turns and fades over 0.9 s.
- **Disabled:** label and rivets ease to 32% alpha when the action has nothing to act on (Tamp down with an empty jar; Tip out with an empty jar and nothing spilled) and on Tamp down and Tip out while a tamp, a tip-out or a break is running; Copy my jar stays live. A tag that was just pressed springs back first and starts to fade 0.16 s later. The fade takes a fraction of a second each way, so a tag finishes springing back before it goes quiet. A disabled tag does not lift, tilt, shine or sink, and its button carries `aria-disabled="true"`. Pressing it plays a short falling tone.
- **Copied:** after a successful copy the third tag reads "Copied!" for 1.6 seconds.

### Sound pin
A cream speaker drawn on the fascia, 44 by 44 target. Two arcs when sound is on, a cross when muted. Strokes are 2.2 units with round caps.

### Motion grammar
Everything has weight. Position changes use damped springs or gravity, not timed easings; the exceptions are the jar's tip-out rotation, which uses a cubic ease in and out, the scoop's trip to a sack and back, which eases from rest to rest on each leg, and the short fades.

| Part | Spring (stiffness, damping) |
|---|---|
| Needle | 110, 12 (90, 19 under reduced motion) |
| Scoop tilt | 160, 16 |
| Receipt length | 140, 17 |
| Ticket wobble | 130, 7 |
| Ticket hop | 230, 13 |
| Sack squash | 260, 13 |
| Sack hover | 240, 22 |
| Tag press | 620, 30 going down; 290, 12.5 coming back |
| Tag hover lift | 170, 19 rising; 170, 24 settling |
| Tag tilt toward pointer | 130, 21 |
| Glass giving (tamp, knock, creak, new jar landing) | 320, 11 |

- **Intro:** on load, for 1.3 seconds and without blocking input: a glint travels across the glass, the seven sacks hop one after another from left to right (0.07 s apart), and the needle twitches once.
- **Pour:** the scoop fetches the grains one scoopful at a time (see Scoop). A trip takes 0.34 to 0.46 seconds, and a scoopful of c grains then empties in min(1.3, 0.2 + √c / 40) seconds: about a quarter of a second for a tweet, half a second for a meeting, a second for Gatsby, and three or four scoopfuls of 1.3 seconds for War & Peace or the Bible. Grains leave the scoop's lip, accelerate at 1500 units/s², drift toward a target column near the jar's centre, and settle. The target wanders slowly from side to side, so the heap is not a perfect cone. The endless pour empties its scoopfuls at 2600 grains per second.
- **Spill:** when the jar is full, further grains hop from the top of the pile onto the rim, slide along the lid, tumble down the outside of the glass, bounce on the counter and come to rest in a heap on either side of the jar. Each heap is a height field of columns 3 units wide that starts 105 units from the jar's centre and peaks about 171 units out. A grain rolls on down any step of two and, three times in four, down a step of one, which leaves a loose slope at repose of about 25 degrees. A heap is at most 16 grains high, lower where there is little room, and the two together hold 1500 grains; when one side is full or has no room on screen, its grains join the other. The mound stays until Tip out. Grains are admitted at a steady rate (about 300 a second, at most 1100 in flight) so the overflow runs for the whole pour instead of one burst; on phones 70% go to the right. Every spilled grain is counted even when it is not drawn. Spilled tokens are counted on the receipt in red.
- **Overflow moment:** once per fill, at the first spilled grain. The flash and dimming described under Elevation & Depth, a glass ping, a crown of 340 grains thrown up off the rim and down both sides, a short shake (amplitude 5), and slow motion: time drops to 18% speed within 0.3 s, holds until 1.1 s and eases back by 1.8 s. The moment is re-armed by Tamp down, by Tip out and by a new jar.
- **Tamp down:** pouring stops. An enamel plate on a rod drops from the fascia (0.3 s), squeezes the pile to 9% of its height (minimum 3 rows) over 0.32 s, then withdraws (finished at 1.15 s). The compacted layer keeps each item's share as horizontal bands. On impact the scene shakes (amplitude 7, decaying quickly), puffs of pale dust rise off the pressed layer and fade within a second, and the glass gives: the jar squashes very slightly about its foot and springs back.
- **Tip out:** pouring stops. The jar lifts 30 units and turns upside down in 0.45 s, its contents fade over 0.4 s while a sample of up to 420 grains falls onto the counter, the mound of spilled grains is scattered outward along the counter, then the jar completes the turn and sets down at 1.5 s with a smaller shake (amplitude 3). Loose grains on the counter rest, fade from 0.9 s and are removed at 1.5 s. Counts, tamps and spill are reset; cracks in the glass are not.
- **Knock:** a new crack draws itself outward from the point struck at one segment every 22 ms. The glass gives on its spring and the scene shakes a little, more at each stage (amplitude 1.75, 2.5, 3.25, 4).
- **Break:** on the fifth knock, or when a cracked jar is filled past what it holds. Time stops almost dead for a beat (6% speed for 0.06 s) and eases back to full speed over the next 0.3 s. A cream disc and a white ring grow from the point struck in 0.34 s, the ring to a radius of 330 units; the disc is gone after a third of that and the ring thins from 11 units to 1 as it fades. 130 shards fly out from the glass, spin, fall at 1500 units/s², bounce on the counter and fade within 0.7 to 1.7 s. Up to 900 of the grains inside are thrown both ways, bounce and settle into the mound on the counter. The scene shakes (amplitude 16) and the flash fires. There is no jar until 0.8 s; then a new one drops from under the awning in 0.26 s and lands at 1.06 s with a thud, a give of the glass and a small shake (amplitude 4). The action ends at 1.3 s. These times run on the slowed clock, so the whole takes a little longer.
- **Idle:** the frame loop stops updating about 90 frames after the last movement and wakes on input, resize or tab return. In WebGL the light keeps swaying for a while longer at half the frame rate, then holds.
- **Resize:** grains in flight are cleared; the pile, the mound and the cracks are kept.
- **Reduced motion** (`prefers-reduced-motion: reduce`): the awning shadow, the fascia cloth and the glass highlights hold still. The scoop stays on the rim and makes no trips: its bowl shows the item's grains while that item pours, switching without a fade, and the whole pour goes in as one, an item of n grains taking min(6, 0.3 + n^0.62 / 55) seconds. Grains are placed in the pile directly with no falling stream; spilled grains are placed straight into the mound. The overflow moment keeps a weaker flash, the dimming and the ping, with no slow motion, no shake and no crown. Tamp down moves no plate: the pile dims to about a third, the compacted layer takes its place and brightens back, with no dust and no glass spring. The jar does not rotate or lift on tip-out and its contents fade instead; the mound is removed without being thrown. A knock shows its cracks at once, with no shake and no give of the glass. A break has no shards, disc, ring, flash, shake or stopped time and no jar coming down: the cracked jar and what it held fade out in about a quarter of a second, up to 260 grains are placed straight into the mound, and a clean jar is left standing. Tamp, tip-out and break run 2.5 times faster. No intro, no idle invitation, no hopping grains, no sheen pass, no tag gestures or copy slip. The needle spring is more heavily damped. Vibration is off. Hover lift, press, the chalk mark, the ghost needle, the red ticket, the cracks, the limits of a cracked jar, sounds and every state change remain.

### Sound and vibration
All sound is synthesized with the Web Audio API; there are no audio files. Audio starts on the first click or key press and is suspended when the tab is hidden. The sound pin or the M key mutes and unmutes; unmuting plays a short confirmation tone.
- **Sack hover:** a very short, quiet triangle tick, only once audio has started.
- **Sack tap:** a short rising sine, pitched higher for each sack from left to right.
- **Scoop dig:** a soft puff of low-passed noise as the scoop goes into the sack, louder for a bigger scoopful.
- **Pour:** looped white noise through a band-pass filter. Loudness follows how many grains landed in the frame; the filter's centre rises from 700 Hz to 3400 Hz as the jar fills. Very sparse pours add single triangle-wave ticks.
- **Spill:** the same noise through a 4200 Hz high-pass, following how many grains spilled.
- **Overflow:** a glass ping, three high sine partials (about 2093, 3140 and 4699 Hz) ringing for up to 0.9 s.
- **Tamp:** a low two-part thud on impact with a puff of low-passed noise for the dust. **Tip out:** a rising triangle sweep, then a softer thud on set-down.
- **Knock:** a short falling triangle tone with a burst of noise through a 5200 Hz high-pass. Each stage is lower, louder and longer: the tone starts at about 3475 Hz on the first knock and 2800 Hz on the fourth, and the noise lasts from about 0.1 to 0.18 s.
- **Creak:** a very short triangle tick falling from 2600–3500 Hz to 1900 Hz, every 0.22 s while a cracked jar nears its limit.
- **Break:** two bursts of noise, one through a 1500 Hz high-pass for 0.7 s and one through 5500 Hz for 0.4 s, over the tamp's low thud, then nine falling triangle tinkles at random high pitches spread over the next 0.56 s. Some of the large shards tick as they hit the counter. The new jar lands with a softer thud.
- **Copy:** two rising tones. **Refused action** and **stopping the endless pour:** a short falling tone.
- **Vibration** (where supported): 8 ms on a sack tap; 10 ms when a pour ends, or 16-30-16 ms if anything spilled; 20-40-30 ms at the overflow moment; 30-40-18 ms on tamp impact; 14 ms on set-down after tip-out; 12 ms on copy; 10 ms on the first and second knock and 10-30-14 ms on the third and fourth; 60-30-100 ms when the jar breaks and 18 ms when the new one lands.

### Accessibility layer
- Both canvases are `aria-hidden`. A visually hidden `h1` and paragraph name and describe the toy. A `noscript` line says the toy needs JavaScript.
- Twelve real `<button>` elements, transparent, are positioned over the drawn sacks, tags, sound pin and jar and repositioned on resize. Each has an `aria-label` that states the action and, for sacks, the approximate token count. The jar's label is "The jar: tap it and the glass cracks, a few more taps break it".
- A visually hidden `role="status"` live region (`aria-live="polite"`) reports the count out of 1,000,000, what was poured and what spilled after each pour ends, after tamp and tip-out, and the copied line after a copy. It also reports the state of the glass in words: "The glass chipped.", "The glass cracked.", "The cracks are spreading. A full jar will not hold.", "The jar is about to break.", "The cracked glass is creaking." and, after a break, how many tokens spilled and that a new jar is on the counter.
- **Keyboard:** 1 to 7 pour the items in sack order, T tamps, E tips out, C copies, M toggles sound, B knocks the jar. Keys with Ctrl, Alt or Meta held and auto-repeat are ignored.
- **Focus ring:** a 3px `cream` outline offset 2px, surrounded by a 7px `ink` ring, on the button's 8px-radius box. The two-tone ring stays visible on the wall, the counter and the fascia.
- Text selection and the tap highlight are disabled on the page; double-tap zoom is suppressed with `touch-action: manipulation`.

## Do's and Don'ts

### Do:
- **Do** paint every new object in the tokens above with the same line weights (1.5 for sticks and outlines, 3 to 3.5 for the scoop and jar outlines), and give it a soft shadow falling right and down from the one sun.
- **Do** keep a flat 2D form of anything drawn in WebGL, so the scene still works without it.
- **Do** put any new words on a physical object in Caveat Brush, with the number to read in `red`.
- **Do** keep the jar the largest object in the viewport in both layouts.
- **Do** give every new control a real DOM button with an `aria-label`, a keyboard key, the two-tone focus ring, and an answer in motion and sound.
- **Do** move things with springs or gravity, and give each new motion a reduced-motion form.
- **Do** keep an item's grain colour identical on its sack, in the scoop, in flight and in the jar.

### Don't:
- **Don't** add a third typeface or use Yellowtail for anything but the sign and a wall note.
- **Don't** add a second light, or blur, glow or gradients for decoration; soft edges belong to the sun's shadows, the jar's glow and the flash at the jar's mouth.
- **Don't** let lighting change which palette colour a surface is.
- **Don't** reuse the seven grain colours for anything that is not that item.
- **Don't** add audio files, images or libraries; the build has none.
- **Don't** show a quantity without the grains, the needle or the receipt carrying it.

## Assets & Provenance

- **`og.png`** (1200 by 630, link-preview image): a headless-Chrome capture of the built page itself in its lit WebGL form, fast-forwarded to mid-pour, re-captured on 2026-12-06. No image generation and no third-party imagery.
- **`fonts/yellowtail-latin.woff2`**: Yellowtail, Latin subset, licensed under the Apache License 2.0.
- **`fonts/caveat-brush-latin.woff2`**: Caveat Brush, Latin subset, licensed under the SIL Open Font License.
- No other raster or vector files ship. Every visual is drawn in code in `index.html`; every sound is synthesized there.

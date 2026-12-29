# Design Language 1: Liquid Glass (the material only)

Specification for web interfaces. It covers the glass and nothing else. Type, layout, navigation and the remaining HIG rules are in the second document.

**How statements are marked**
- **[G]** seen: derived from the reference images in `../references/`. The images are compressed stills, so all dimensions taken from them are estimates (±20%).
- **[A]** documented: backed by Apple, sources at the end.
- **[E]** own decision for the web, not prescribed by Apple.

Implementation: `liquid-glass.css`, `liquid-glass.js`. Sample: `sample.html`, picture of it: `sample.png` (with every lens pressed and the menu open). Photo in it: CC0, credit in `../test-website/IMAGE-CREDITS.md`.

---

## 1. The essence

Liquid Glass is a clear, thick pane with a rounded, polished edge. It does not just scatter the background, it **bends** it: Apple calls this “lensing” and explicitly contrasts it with earlier materials that scattered light **[A1]**. You recognize the shape by its edge, not by its fill. The center stays calm so that symbols remain readable.

Four sentences to measure every implementation against:
1. **Everything happens at the edge, almost nothing in the middle** (`01`, `10`, `94`).
2. **You can see through it.** The glass has hardly any color of its own; it takes on that of the background, brighter and more saturated (`02`, `86`). Legibility comes from the tone and halo of the symbols, not from a milky surface.
3. **Still at rest, alive when touched**: the lens only appears when you grab it (`30`, `31`) **[A1, A2]**. Whatever you press gets larger, never smaller.
4. **One body stays one body.** A thumb becomes a lens, a button becomes a menu: the same shape transforms; nothing is faded out and replaced by something else.

Blur + white surface + border is glassmorphism, not Liquid Glass.

---

## 2. The optical layers

From back to front. `H` = half the short side of the element in px.

| # | Layer | Regular light | Regular dark | Clear | Tinted | Lens (dragging) |
|---|---|---|---|---|---|---|
| 1 | Outer shadow | `0 8px 24px` 12% + `0 1px 3px` 7% | 30% | like Regular | like Regular | `0 5px 14px` 14% + `0 1px 3px` 12% |
| 2 | Blur | 0.6 px (bar 2 px, menu and other large surfaces 1 px) | same | 0.5 px (`soft`: 0.35, 35% dimmed: 1.5 px) | 0.6 px | 0 |
| 3 | Refraction | §2.1 | same | same, with a hint of color fringe | same | same, strong color fringe |
| 4 | Saturation / brightness | 1.6 / 1.02 (bar 1.7, over colorful content 1.45 / 1.25, menu 0.95 / 1) | 1.6 / 0.88 (bar 1.7 / 0.62, menu 1.15 / 0.67) | 1.4 / 1 (`soft`: 1.7 / 0.91) | filter multiplies with the color (§3); fallback 1.4 / 0.5, over dark content 0.9 | 1.05 / 1 |
| 5 | Fill | `rgb(250 250 253 / .2)`, bar 24% (over colorful content 34%), menu white 38% | `rgb(28 28 33 / .16)`, bar 28%, menu `rgb(16 16 22 / .27)` | white 10% (`soft`: black 15%) | none; fallback color 66%, pressed 80% | white 6%; tab bar and segment have white 58% in the body (dark `rgb(70 73 84)` 50%), sharply bounded at the refracted bar edge; fully clear above and below |
| 6 | Inner light at top and bottom, plus thickness: soft inner shadow at the edge, stronger at the bottom (`--lg-depth`) | white 10%, thickness `rgb(38 50 86 / .17)` | 5%, thickness white 5% | 8%, no thickness (dimmed 6%) | brightened color at the edge | dark hint at top and bottom, 8% (dark 20%) |
| 7 | Specular edge: arc / counter-arc / flanks | 18 / 12 / 0% | 26 / 18 / 4% | 36 / 28 / 6% (35% dimmed: 45 / 36) | 42 / 30 / 5% | top 40, bottom 60%, sides 0 (dark 12 / 20) |
| 8 | Outer hairline 0.5 px | blue-gray 16% | black 28% | 12% | 16% | black 14% (dark 60%) |
| 9 | Halo around text and symbols, 2 + 6 px soft (none in the menu) | white 55% | black 50% | – | – | – |

The numbers are **[E]**, tuned to the observations below.

### 2.1 Refraction

**Seen [G]**
- `01`: A grid line running toward the capsule edge stays straight for about 75–80% of the way, then bends sharply and runs along the edge. Band ≈ 20–25% of `H`. Right at the edge you see what lies almost in the center: offset ≈ 0.9 `H`.
- `02`: On the large round button there is a strip of sky between the edge and the blossom, although the blossom reaches the edge there. The piece of blossom itself sits almost at its true position inside; so the steep part of the edge is narrow (≈ 20–35% of `H`), but the offset within it is very large.
- `10`: Text under the bar is cut off cleanly at the edge and appears inside shifted, soft and pale.
- `94` (left; native according to the author) and `11`: In the dragged thumb, the track is **smaller** than outside (≈ 0.75–0.85×), its end sits concentrically in the capsule, and a slit of background appears at the top and bottom.
- `j01` (real iOS app, the most important model for the bar lens): Symbols and text bend at the lens edge and carry rainbow fringes there; the letter cut by the edge continues straight and white outside. Inside, everything is in the selection color, exact to the pixel. At the top and bottom there is a compressed band of background with a strong color fringe. The center is clear and undistorted, the edge a fine **dark** line without a white border.

**Model [E]**: Every glass is the same lens, only of a different width. One single smooth curve; two curves with a kink between them produce jagged edges.

```
B    = depth of the bevel in px, inside it the glass is flat
u    = 1 − depth / B                                      (0 center … 1 edge)
S    = max(0, (u − 1 + fold) / fold)²                     soft transition into the rim
g(u) = u / (zoom⁵ + (u/.96)⁵)^(1/5) · (1 − S) + edge · S   where the eye looks; with zoom 1 simply u instead of the fraction
d    = B · (u − g)                                        positive = sample INWARD
```
Before the rim, the background is compressed toward the edge (negative); at the very outside, the view curves back inward: the subject closes before the edge and is mirrored in it. The **bar lens** leaves the center at 1:1 and only compresses from u = .48 (`swell`: g = u + swell · smooth step). Its flanks have their own values, blended by nx²: at the sides symbols bend, at the top and bottom the bar edge runs straight through.

| Variant | B | zoom | fold | edge | Color fringe |
|---|---|---|---|---|---|
| regular, tint | min(`H`, 24 + .22 `H`); from `H` 90 fixed at 34 px | .7 | .36 | .3 | 0 |
| clear | `H` | .76 | .25 | .4 | 10% |
| Switch (`H` < 26) | `H` | .7 | .3 | .3 | 50% |
| Slider | `H` | 1 | .3 | .68 | 50% |
| Bar, segment top and bottom | `H` | 1, `swell` .14 | .14 | .02 | 85% |
| Bar, segment sides | `H` | 1, `swell` .03 | .28 | .36 | 85% |

Offset in px for checking (depth as a share of B; negative = outward):

| Example | B | 0 | 10% | 25% | 50% | 75% | 100% |
|---|---|---|---|---|---|---|---|
| Button 44 px, regular | 22 | 15 | 6.7 | −1.6 | −4.1 | −2.3 | 0 |
| Bar 62 px, regular | 31 | 22 | 9.3 | −2.2 | −5.7 | −3.3 | 0 |
| Plate 200 px, regular | 34 | 24 | 10 | −2.5 | −6.3 | −3.6 | 0 |
| Button 128 px, clear | 64 | 38 | 11 | −6.2 | −8.9 | −5 | 0 |
| Switch lens 38 px | 19 | 13 | 4.8 | −2.1 | −3.5 | −2 | 0 |
| Bar lens 76 px, top | 38 | .8 | −2.2 | −4.4 | −.1 | 0 | 0 |
| Bar lens 76 px, side | 38 | 14 | 3.4 | −1 | 0 | 0 | 0 |

`--lg-strength` (0 to 2, default 1) sets the overall refraction. Rim, light and shadow stay the same: **more effect comes from refraction, never from a brighter rim.**

Rules:
- The edge refracts the most. Even distortion across the whole surface is wrong.
- Small glasses are lens all the way through, large ones only at the edge: in a plate, text stays above flat glass.
- **Lens: the rim folds, the center is sharp.** In the slider, the track runs straight through at the same thickness and only widens softly at the edge (`a07`, `31`). The switch track is ≈ 0.72× as tall inside, with a bright band of background with rounded ends above and below it (`a03`, `a05`).
- Lenses never sample beyond their own edge, not even for blue (soft limit). Otherwise holes or colored stripes appear at the edge.
- **The lens also refracts the symbols of bar and segment** (`j01`). It carries a copy of them in the selection color; the original is cut out beneath it and stays unchanged outside. That way the color changes in the middle of a letter, exactly at the edge. At rest, nothing is distorted.
- Regular is blurred **first** and then refracted, never the other way around: the bent contours stay sharp.
- Rectangular plates need a smoothly rotating normal in the corners, otherwise a seam appears on the diagonal.

### 2.2 Specular edge
- **[G]** About 1 px thick, brighter than everything beneath it. Its brightness is **uneven**: strong on two opposite arcs, weak in between. `02`: bright at the bottom right, on small buttons also at the top. `11`: lens brightest at the bottom and right. `62`: plate fine all around, strongest at the top left. `05`: on thick glass digits, one light edge each on the inside and outside.
- **[A1]** Highlights follow the geometry and travel during interaction.
- **[E]** The light axis is almost vertical (158°): top, slightly left ↔ bottom, slightly right. The sides stay clearly darker. Technique: one gradient (arc, flank, counter-arc) on `::after`, masked out down to 1 px. No JS. The light stays so thin that the color of the background dominates: over colorful content the edge is a brighter step of **the same** color, never a white line. The lens instead takes a fine dark hairline all around and only a hint of light at the top and bottom. An evenly bright ring is wrong. `mix-blend-mode` does not help here: in Chromium it switches off the entire glass.
- **Measuring:** brightness of the edge minus the brighter neighbor (0–255), averaged over the perimeter. Models: `02` 13–22, `a14`/`a18` around 52. Here, search button over colorful content: 0.7 at 1×, 2.8 at 2×, 0.9 at 3×. Over white, the edge is darker than the background. From about 35 it reads as a white border on colorful surfaces.

### 2.3 Color and brightness
- **[G]** Clear brightens like ≈ 15% white: `02` sky (91,152,197) → (119,174,218); `23` water (30,126,130) → (44,151,154).
- **[G]** Regular light pulls strongly toward white: `23` sky (89,148,185) → (180,212,233). `40`: even pink turns pastel.
- **[G]** Dark Regular varies: `11` lifts black to ≈ (96,92,96), `57` stays at (24,21,30). We deliberately stay close to `57`; the rim carries the shape.
- **[G]** `86`, Clear setting: the background becomes brighter **and** more saturated. Hence saturation > 1.

### 2.4 Shadow
- **[A1]** Stronger over text, weaker over a light solid color; larger surfaces cast deeper shadows.
- **[E]** Over a light, empty background there is nothing to refract. There, the hairline, specular edge, inner shadow (thickness) and drop shadow show the glass, not a white surface.
- **[E]** Three levels: `plain` 7%, default 12%, `busy` 22%. Soft and offset downward, never colored and never a hard band.

### 2.5 Color fringe (dispersion)
- **[G]** Strong in the dragged bar lens: `j01` shows a band of blue, red and yellow at the top and bottom and fringes on bent letters. Fine on the switch (`a03`, `a05`), otherwise barely visible (`01`, `94`).
- **[E]** Color only appears where refraction is strong and the background has contrast: red is shifted less, blue more. Bar and segment 85%, switch and slider 50%, Clear 10%, Regular and Tinted none. On 1× screens only 40% of that, and none at all on small symbols, where it would break up into colored dots. The center stays free of color. A painted-on rainbow border is wrong.

### 2.6 Resolution of the reflection **[E]**
Chromium displaces with 8 bits per axis and without interpolation: a single map shows stair-stepping, and blurring to hide it costs the reflection its sharpness. Therefore:
- Maps at device resolution (1× to 3×, at most 420,000 pixels per map).
- **Four maps per shape**, each computed with an offset of a fraction of a pixel (rotated grid); the picture is their average. This is true 4× antialiasing and replaces any post-blur.
- For a strong color fringe, six samples in Chromium, four in WebKit, plus 0.55 px of smoothing in the outermost band only. Fewer would break up into individual color stripes.
- The calm center is neutral in all four maps, so it is pixel-exact.
- Maps are cached by size, radius, optics and pixel density (48 shapes) and recomputed on zoom or when moving to another screen.

---

## 3. Variants

| | Regular (default) | Clear | Tinted |
|---|---|---|---|
| When | everywhere, especially with text, lists, menus | only over photo/video | exactly one main action |
| Behavior | adapts brightness, shadow and symbol color | **not** adaptive **[A1]** | like Regular, color shifts with the background **[A1]** |
| Symbols | automatically dark or light | white, bold, large | white |
| Image | `10`, `21`, `23` | `02`, `04`, `22` | `23` (yellow, blue, purple) |

**Clear only when all three apply [A1]:** (1) over media-rich content, (2) the content tolerates dimming, (3) the symbols on it are bold and bright. Over a light background, Apple recommends dimming by **35%** **[A3]**: `data-lg-dim`. `04` shows it over film. For individual large symbols over a mid-bright background (sky), `data-lg-dim="soft"` is enough (15% and stronger saturation, so the background turns colorful rather than gray) **[E]**; `02` does not dim at all, but does not reach 3:1 there.

**Do not mix Regular and Clear [A1]**, meaning not within the same group of elements. (The sample shows them side by side only for comparison.)

**Tint [A1]** only for the most important action; otherwise color belongs in the content. **[E]** Tinted glass does not cover, it **multiplies**: result = color × (0.55 + 0.45 × background). Over white you get the pure color, everything darker stays visible in it, and it never becomes brighter than the color. So white on the color must have ≥ 4.5:1, and then it holds everywhere. At the thin edge the color is lighter. Without refraction (§11) the fallback applies: color 66% over a background darkened to 0.5 (over dark content 0.9).

---

## 4. Shape

- **Capsule** (`radius = H`) is the basic shape for buttons, bars and search fields; a circle for single symbols (`10`, `15`, `50`). **[A2]** Capsule radius = half the height.
- **Concentric [A2], without exception: inner radius + gap = outer radius.** The gap is the same at the top, bottom and sides. The CSS never holds a second number, but `calc(outer − gap)`:

| Outer | Gap | Inner |
|---|---|---|
| Tab bar 31 (`--lg-h` 62 / 2) | 4 (`--lg-gap`) | selection, cell 27 |
| Segment 22 (44 / 2) | 4 | thumb 18 |
| Lens 38 or 31 | 7 or 9 (`--lg-over`) | bar 31 or segment 22: at the ends, the lens protrudes as far as it does at the top and bottom |
| Switch track 14 (28 / 2) | 2 | thumb 12 |
| Menu 26 (`--lg-rad`) | 10 | row 16 |
| Plate 30 | 18 | cover image 12 |
| Color area 42 | 20 | button 22; the menu that grows out of it has the same radius of 22 |

  The same goes for the focus ring: it sits exactly in the gap (bar, segment) or follows the slider thumb or switch track, and its radius is their radius + gap.
- **Plates** (menu, sheet) are rounded rectangles: 26–36 px **[E]**, based on `40`, `41`, `62`.
- Separate groups have air between them: bar and search button (`10`, `14`) ≈ 8–12 px.
- No sharp corners, no partial surfaces, no glass stretched to the edge of the screen.

---

## 5. Size changes the material

**[A1]** When glass grows, for instance from button to menu, it appears thicker: deeper shadow, more pronounced refraction, softer scattering. Small elements flip between light and dark, large ones do not, because that would be distracting. When the system theme changes, all of them follow.

| Level | `H` | Examples | Blur | Shadow | Flips? |
|---|---|---|---|---|---|
| s | < 40 px | button (bar) | 0.6 px (2 px) | normal | yes |
| m | 40–89 px | control plate | 0.6 px | normal | yes |
| l | ≥ 90 px | menu, sheet, sidebar | 1 px (over text up to 3 px) | `0 18px 50px`, 1.5× | no; a menu takes the tone of its button |

The limits are **[E]**. The script sets `data-lg-size` by itself. The bevel grows in absolute terms but shrinks in relative terms (100% → 34% of `H` at 200 px), consistent with `62` and `82`: large plates show only a narrow lens rim.

---

## 6. Light, dark, adaptive

- What counts is the **content underneath**, not the system theme. Symbols flip together with the glass **[A1]**.
- On the web, no script can read out the background. So the page declares its areas: `data-lg-bg="dark busy"` **[E]**. The script changes the tone while scrolling, with a 280 ms transition. Without a declaration, `prefers-color-scheme` applies.
- Dark glass is darker smoke with a fine edge, never pure black (`57`, `60`). Glowing colors underneath may shine through (`11`, green light).
- Over white, glass needs a little gray, a hairline and a shadow, otherwise it disappears. `10` shows (232,232,230) over white.

**Legibility on clear glass [E].** Order of measures, with the fill coming last:
1. **Report the tone correctly.** `data-lg-bg` for each area, also for parts of an image (dark pier in a bright photo). This is the strongest lever.
2. **Halo** in the opposite color around text and symbols (`--lg-halo`). Not in the menu: the halo smears on clear glass. There, tone, font weight 600 and an even, thin tone in the surface carry the text.
3. Semibold text, at least 11 px, never thin. Stronger selection and warning colors than in the content.
4. Brighten or darken the background (`--lg-bright`): this is what the bar does over colorful content (light 1.25, dark 0.62). Only then more fill, and only there.

Calculated from fill, brightness and background, without halo and saturation:

| Combination | over black / mid gray / light gray 200 / white |
|---|---|
| Black on light button | 1.5 / 7.0 / 13 / 19 : 1 → over dark content the tone must flip |
| White on dark button | 20 / 6.0 / 2.9 / 1.8 : 1 → over light content the tone must flip |
| Black on light bar | 1.8 / 7.4 / 14 / 19 : 1; over colorful content (`busy`) 2.6 / 11 / 19 / 19 |
| White on dark bar | 20 / 10 / 6.2 / 4.3 : 1 |
| Black on light menu | 3.4 / 9.7 / 15 / 21 : 1 → more fill over large black text (Design Language 2: 56%, 6.5 : 1) |
| White on dark menu | 20 / 9.9 / 5.7 / 3.9 : 1 → not over white pages |
| White on Clear `soft` | 21 / 6.0 / 2.8 / 1.7 : 1 → large symbols only, not over clouds |
| White on Clear + 35% | 21 / 7.7 / 3.8 / 2.4 : 1 → large symbols only |

**Measured** on the test page while scrolling (pixels directly behind the text, without the halo, 10th percentile, 390 to 1920 px): menu rows ≥ 5.2, tabs ≥ 5.9, other text ≥ 7, symbols in the bars ≥ 4.2, media symbols ≥ 3.4 (limit 3). A button over a bright spot in dark surroundings needs its own area: `data-lg-bg="light busy"` directly around the button (test page, “Options” over the yellow circle).

**Selection color:** `--lg-active` light `#003a94`, dark `#a5deff`. The selection surface covers 50% (light `rgb(232 234 240)`, dark `rgb(104 104 114)`, in dark bars `rgb(74 74 86)` 58%). While dragging, exactly what lies inside the lens is colored. Define your own accent colors as a pair in the same way, and measure them.

---

## 7. States and motion

What moves is the material, not the opacity. Durations and curves are **[E]**; Apple gives no numbers.

| State | What happens | Duration | Curve |
|---|---|---|---|
| Rest | still, no shimmer, no loop | – | – |
| Press | **grows**, never shrinks: 1.08 on small to 1.04 on wide buttons (`--lg-grow` = 1 + 7 px / longest side), for at least 110 ms even on a short tap; light spreads from the finger (radius 110 px, white 55%, dark 28%, clear 22%, `soft` 5%, tinted 6%), **beneath** text and symbols. If the button is in a glass group, the group grows | 460 ms | `--lg-spring` |
| Release | springs back with a small overshoot | 460 ms | `--lg-spring` |
| Thumb becomes lens and back | **one body**, one value `--lg-live` 0 → 1: size 0.66 → 1, fill falls with 1 − live² (grow first, then clear up); rim, shadow and refraction strength follow along. The size snaps to whole pixels, otherwise Chromium draws the refracted background next to the edge. There is a thumb in every frame | ≈ 200 ms to full | spring 300 / 25 |
| Lens travels | follows the finger. Bar: up to 12% longer; slider: when dragged fast, up to 16% longer and 12% flatter (`a07`) | ≈ 420 ms | spring 300 / 26 |
| Button becomes menu | §7.1 | ≈ 400 ms | spring 230 / 25 |
| Menu closes | the same path back, rows go first | ≈ 300 ms | spring 330 / 35 |
| Merge, split | a neck between the two bodies that breaks last | 480 ms | `--lg-settle` |
| Tone changes | fill and symbols crossfade | 280 ms | ease |
| Appear | from scale .9, glass and content together | 320 ms | ease |

### 7.1 Button becomes menu
The **entire glass body of the button becomes the menu** (`a28`, `a31`). There is no second window next to or below the button.
- Start shape = rectangle, radius, fill, blur and refraction of the button. End shape = menu. In between, a single surface grows; the corner radius is never distorted.
- **One corner of the menu lies exactly on the corner of the button** and stays put. The available space decides which one: from the right half of the screen it grows to the left, and upward if there is no room below.
- The button's symbols fade out during the first 30%, menu rows fade in from 88%, otherwise they would stick out over the edge of the still growing glass. The same happens in reverse; in the end the button is back with its symbol.
- If the trigger is in a glass group (“…” next to other symbols), the whole group transforms.
- Triggers without glass (a symbol in a list) start with their own surface and turn into glass along the way.
- Tapping outside only closes the menu and triggers nothing. It can be reversed at any point during the motion.

### 7.2 Clear menu **[E]**
The menu is clear glass from the same family as the media buttons and the plate: shapes beneath it stay sharply recognizable and bend at the edge. Three mistakes make it look wrong: strong blur (from about 4 px: frosted glass), oversaturated colors brighter than their surroundings (candy), and a white halo around the text. Over colorful content the **dark** menu is the calmer one: `data-lg-tone="dark"` on the menu, even if the button is light; the tone transitions while opening.

### 7.3 Notes
- **[A1]** Glass reacts immediately, flexes like gel, glows outward from the point of touch and “materializes” instead of merely fading in.
- **Lens [G]** `11`: protrudes at the top and bottom; symbols undistorted in the center, bent at the edge (`j01`). **Bar and segment share the same lens** [E]: calm neutral body, one sharp bright band of background above and one below, soft shadow, same springs. No glow, no gradient in the body. The body fill ends exactly where the refracted bar edge appears (`--lg-band`, computed by the script). At rest, the selection is just a gray surface (`10`, `12`), the same one that becomes the lens when touched.
- **Merging [G]** `01`, `21`, `25`: The neck is round and wide, and the edge runs through without a seam. Calculation: smooth minimum of two distance fields, `k` ≈ 0.5–1 × height. Only elements of the same group merge.

---

## 8. Components

| Component | Glass | Dimensions **[E]** | Material rule | Reference |
|---|---|---|---|---|
| Tab bar | regular | 62 px tall, inner padding 4 px | rest: gray selection; dragging: lens + 7 px overhang, refracts symbols and background | `j01`, `10`, `11`, `12` |
| Button | regular | ≥ 44 px, capsule | one action tinted | `15`, `23` |
| Round button | regular, clear over media | 44–62 px | symbols only, no text | `22`, `50` |
| Switch | the track is **not** glass | track 64×28, thumb 38×24 → lens 58×38 (≈ 1.5×, `a01`–`a03`) | thumb white, lens only while pressed; the thumb can be dragged, and the track already takes the color of the thumb's side during the drag (`data-side`); value and `change` only on release, and only if it changes | `a03`, `a05` |
| Slider | the track is **not** glass | track 6 px, thumb like the switch | thumb flush with the track ends. Fill = value × full track length: nothing at 0, everything at 1, also inside the lens; it always ends under the thumb, in its center at half value. The invisible system thumb has the same width, so pointer and thumb coincide | `a06`–`a08` |
| Segment | flat gray track | 44 px, lens + 9 px | white thumb at rest (light gray in dark), the same lens as the bar while dragging; text refracts too and stays neutral | `a10`, `a11` |
| Menu | regular, level l | radius 26, padding 10, row 44 | **is** the transformed trigger, §7.1, and clear, §7.2; rows without glass of their own | `a28`, `a30`, `40` |
| Sheet | regular, level l | radius 38 (button 22 + 16), distance to the edge 8 px | the higher it is pulled, the more opaque **[A2, A4]** | `43`, `80` |
| Search | regular | like button or bar | its own glass group next to the bar | `10`, `13`, `14` |
| Media controls | clear, center one larger | 76 / 128 / 76 px | symbols only, white, filled; over a mid-bright subject | `02`, `04` |
| Media plate | regular dark | radius 30, padding 18 | tracks and symbols flat on the glass | `62`, `70` |

Switch and slider are the exception where glass is allowed in the content area, and only during interaction **[A3]**.

---

## 9. Do and don't

**Do**
- Use glass only for controls that float **above** content **[A3]**. Sparingly: 1–3 glass groups per view **[E]**.
- Put something under every glass that can visibly be refracted. Without content underneath, the effect is gone.
- On glass, use only fills, transparency and symbols, no second glass **[A1]**.
- Dissolve content slightly at the scroll edge before it runs under a bar **[A1]**.

**Don't**
- Let buttons shrink when pressed. Hang a menu below the button as a separate window. Crossfade thumb and lens as two parts.
- Bury missing legibility under more fill before the tone is right.
- Build cards, lists, articles or the page background out of glass **[A3]**.
- Use blur over 3 px, which kills the refraction, or frosted glass in the center of Clear.
- Use an even white border, neon glow, rainbow border or decorative gloss stripes.
- Distort text **on** glass at rest. Symbols refract only in the dragged lens and only at its rim.
- Keep things constantly moving at rest.

---

## 10. Accessibility settings

**[A1]** Apple changes the same layers; so do we:

| Setting | Behavior |
|---|---|
| `prefers-reduced-transparency` | refraction off, symbols lie undistorted above the lens, blur 24 px, fill 94% (Clear, also dimmed: dark 86%) |
| `prefers-contrast: more` | almost white or almost black (tinted glass keeps its color, 20% darker), solid 1.5 px outline in the symbol color |
| `prefers-reduced-motion` | no spring, no scaling; the selection jumps, the menu is there immediately |

Keyboard focus: 3 px accent ring outside the edge. Hit area ≥ 44 px. Copies in lens and glass are `aria-hidden` and `inert`, so screen readers read each label once. Never show state through glass alone (color **and** surface of the selection, `aria-current`).

---

## 11. Implementation

```html
<link rel="stylesheet" href="liquid-glass.css">
<script src="liquid-glass.js" defer></script>

<section data-lg-bg="dark busy" data-lg-mirror> … content … </section>   <!-- what lies underneath; mirror: refract in Safari and Firefox too; ="page": also under fixed bars -->

<button class="lg">Regular</button>
<button class="lg" data-lg="tint" style="--lg-tint:#b02bd0">Main action</button>
<button class="lg lg-icon" data-lg="clear" data-lg-dim aria-label="Pause">…</button>
<div class="lg" style="border-radius:30px;padding:20px">Plate</div>

<nav class="lg lg-tabs"><button aria-current="true">…</button><button>…</button></nav>   <!-- + lg-seg = segment -->
<label class="lg-slider"><input type="range" aria-label="…"></label>
<label class="lg-switch"><input type="checkbox" aria-label="…"></label>

<button class="lg lg-icon" data-lg-menu="more" aria-label="More">…</button>              <!-- becomes the menu itself -->
<div class="lg lg-menu" id="more" role="menu"><button>Share</button><button>Rename</button></div>
```

| Interface | Purpose |
|---|---|
| `data-lg` | `regular` (default), `clear`, `tint`, `lens` |
| `data-lg-tone` | force `light` / `dark`; otherwise automatic. On a menu: its own tone instead of that of its button |
| `data-lg-bg` (area) | `light` / `dark`, plus `busy` (text, patterns) or `plain` |
| `data-lg-mirror` (area) | Safari 26.4+ and Firefox: glass above this area truly refracts it (see below). With the value `page`, glass that stays put while scrolling (`fixed`, `sticky`) does too. Set it on a wrapper around the entire content or on each section; the bar itself is best placed outside. `<html data-lg-mirrors="off">` switches it off, `on` forces it |
| `data-lg-dim` | dim Clear: 35% without a value, `soft` 15% |
| `--lg-strength` | strength of the refraction, 0 to 2, default 1. When changed on `:root`, everything follows immediately; when changed on a single element, call `LiquidGlass.refresh(el)` afterwards |
| `data-lg-optics` | JSON, overrides `bevel` (px), `zoom` (< 1 shrinks), `fold`, `edge`, `swell`, `side`, `disp` |
| `<html data-lg-warps="off">` | do not refract symbols in the lens in WebKit and Firefox; they then lie above it |
| `<html data-lg-glide="0.6">` | touch devices with Safari: how far the refracted picture in fixed bars moves along with the page between two frames, 0 (off) to 1. Read on load |
| `<html data-lg-ahead="25">` | same place: lead of the copy in ms. One and a half frames if not given |
| `--lg-active` | color of the selection, can be overridden per tone |
| `data-lg-blob` + `data-lg-k` | merged shape: `[[x,y,w,h,r],…]` in px, the element needs a fixed size |
| `lg-off` | hidden state (sheet, dialog); removing the class makes the glass appear |
| `data-lg-menu="id"` | makes a button the trigger of `.lg-menu#id`. The script handles the transformation, choice of corner, arrow keys, Home/End, Escape, Tab, tapping outside, returning focus, `aria-expanded`, `aria-haspopup`. One menu may serve several triggers |
| `lg-menu` (event on the trigger) | shortly before opening, `detail` = menu: fill in the content now. Rows: `<button role="menuitem">` or `menuitemradio` |
| `LiquidGlass.openMenu(button, menu)`, `closeMenu()`, `menuOpen` | the same from your own code |
| `--lg-font`, `--lg-rad` | font of the glass parts; corner radius of the menu |
| `--lg-h`, `--lg-gap`, `--lg-over` | bar, segment: height, inner gap, overhang of the lens. All radii follow from these. `--lg-gap` also applies to menu and switch |
| `--lg-focus` | color of the focus ring, automatically lighter in dark |
| `lg-change` (event) | selection in `.lg-tabs`, `detail` = index; `nav.lgSelect(i)` sets it |
| `LiquidGlass.init(el)` | register glass that was inserted later |
| `LiquidGlass.refresh(el)` | recompute after an attribute or blob change; without an argument all of them, including the mirror copies |

Size and radius are observed; the map is rebuilt and only swapped in once it has been decoded.

**Rules that otherwise make glass fail in the browser**
1. Never set `opacity`, `filter`, `mask`, `clip-path`, `mix-blend-mode` or `will-change` for them on `.lg` or an ancestor: the glass can then no longer see the page behind it. Use `lg-off` for fading in.
2. `.lg` is `position: relative`. For fixed bars use a wrapper with `position: fixed` (or set the position through an inline style or a more specific rule).
3. No `overflow: hidden` on `.lg-tabs`, the lens protrudes.
4. About 10 simultaneously visible glasses as the upper limit **[E]**, and avoid surfaces wider than 600 px: each refraction costs four passes, the dragged bar lens six. In Chromium, glass with a fine color fringe (`disp` up to .1) refracts with one sample instead of four while the page scrolls: no color fringes, but smoother. The full picture is back 250 ms after scrolling. Menus and dragged thumbs are exempt.
5. Closed menus are `display: none` and never count toward the layout, wherever they are in the document.
6. Menus with fixed content are prepared on load; newly filled ones compute their map when first opened (a few hundredths of a second).

### Which browser shows what **[E]**

| | Buttons, plates | Bars, search, menu | Dragged lens |
|---|---|---|---|
| Chrome, Edge (desktop, Android) | true refraction | true refraction | symbols and background refracted |
| Safari 26.4+, all iOS browsers from then on, Firefox | true refraction of a mirror copy if the area carries `data-lg-mirror` | menu: true refraction of the mirror copy once it has settled; bars and search with `data-lg-mirror="page"`, otherwise fallback | symbols and track refracted; band at the top and bottom only via `data-lg-mirror` |
| Older Safari | fallback | fallback | symbols and track refracted if the browser test succeeds; otherwise symbols above the lens |

Fallback (`html[data-lg-refracts=false]`) = blur, saturation, specular edge, shadow. It looks good, but it is **not** lensing. Call it what it is, do not hide it.

WebKit and Firefox do not support `url()` in `backdrop-filter`, but they do in the ordinary `filter` on an element's own content. So there the script refracts copies:
- **Lens:** a copy of the symbols or the track inside the lens, with the original cut out (the same in Chromium). The script checks once with a test image whether the filter works. The overhanging rim additionally shows a mirror copy of the page.
- **Mirror copy:** a copy of the marked area inside the glass, aligned exactly, passed through the same map. Applies to buttons and plates that lie entirely on the area and scroll with it. An open menu only gets its mirror copy at the end of the motion, otherwise it would stutter; from a fixed bar without `page` only while the page is at the top (after that, the scroll edge lies in between), and never from a dialog. Not for merged shapes, glass within glass, or glass over 100,000 px².
- **Fixed bars** refract all areas with `data-lg-mirror="page"` that currently lie beneath them. While scrolling only the copy moves, nothing is rebaked. Other glass on the page, such as tinted buttons, is visible in this copy. The copy does not know about a blur or gradient edge between content and bar: leave out `page` there.
- **Fixed bars in motion.** Safari on iPhone and iPad scrolls independently of the script, so the picture in the glass would otherwise arrive too late. Therefore:
  - As long as the page is moving, one sample refracts instead of four. The anti-aliased version returns 250 ms after scrolling.
  - The copy lies where the page will be one and a half frames later. Speed and change of speed come from the last five frames.
  - Between two frames of the script, Safari itself moves the refracted picture along, 60% of the way. More makes it stick closer to the page but lets the refraction wobble inside the button. The picture extends 24 px beyond the glass at the top and bottom, so a strip without refraction never shows.
  - Above 3 px/ms the copy disappears within two frames, leaving the plain, clear glass. Below 2 px/ms it returns softly.
  - When pulling past the end of the page, the picture moves along. Next to the area the real background shows through.
- The copy sits in the shadow DOM: no duplicate text or ids. For buttons and menus, other glass in it stays empty; input fields, video and canvas always stay empty. Text, images, class, style and size of the area are observed, as is the end of transitions; running animations and inner scroll positions are not. Expensive copies are only renewed after scrolling. At most 400 elements per area, 1500 with `page`; if a wrapper is larger, the `page` areas inside it apply.
- **Detection** of mirror support: Firefox, and WebKit with `display: grid-lanes`. From 26.4, Safari closes the gaps in `feDisplacementMap` **[W1]**. Filters outside the screen can leave black boxes there **[W2]**, so the script only attaches them to visible glass.
- **Cost:** with software rendering, dragging the bar lens takes about one and a half times as long per frame as a lens without refracted symbols.
- **Tested** in WebKitGTK 2.52, Firefox 162 and Chromium, bars also while scrolling (without the lead, the copy deviates by less than 0.3 px in every frame). Judged by hand and accepted on an iPhone with iOS 27.2: refraction, scrolling, rubber-banding; measured at a constant 60 frames per second. On the test page with an RTX 4060 (a single run without a visible window), v2 reaches 177 frames per second instead of 148 on a 180 Hz display. On a Raspberry Pi 4 the glass still stutters (10 instead of 8 on the test page); there is deliberately no automatic switch to plain glass. **Not** tested: iPad, and detection in the individual Safari versions.

---

## 12. Checklist “Does it look real?”

0–10 per criterion. 10 = indistinguishable from the reference, 7 = small deviation, 4 = recognizably a replica, 0 = missing. Check at 2× in Chrome, with the detail enlarged ≥ 3×. **Goal: average ≥ 8, none below 7.**

| # | Criterion | How to measure | Reference |
|---|---|---|---|
| 1 | Edge bends the background | a line or text running under the edge visibly bends | `01`, `10` |
| 2 | Band width is right | small glasses lens all the way through, large ones only in the outer band (§2.1), strongest at the edge | `01`, `02` |
| 3 | Calm center | bar lens and plate: a straight line deviates ≤ 1 px in the center | `01` |
| 4 | Specular edge | ≈ 1 px, two opposite arcs brighter, weak in between, on average at most 35 brighter than its neighbor and in the color of the background | `02`, `11`, `62` |
| 5 | See-through and color | the subject under button, bar and menu can be named, brighter and more saturated; fill as in §2 | `02`, `86` |
| 6 | Clarity | bent contours at the edge sharp and without stair-stepping at 1×, 2×, 3× | `23`, `86` |
| 7 | Legibility | text ≥ 4.5:1, large symbols ≥ 3:1 at the least favorable spot | `10`, `41` |
| 8 | Shadow and depth | floats, soft shadow; stronger over text than over a solid color | `10`, `14` |
| 9 | Thumb and lens | frames every 16 ms: always exactly one body, no jump, no gap; lens clear, protrudes, symbols bend at the edge, dark hairline | `j01`, `a03`, `a07` |
| 10 | Rest, press, menu | thumb white, no constant motion; pressed things grow; with the menu open the button is gone and one corner lies in its place | `30`, `a28` |
| 11 | Dark and adaptive | tone fits the content, symbols flip along, edge stays fine | `11`, `57`, `60` |
| 12 | Shape | capsules, separate groups; inner + gap = outer everywhere, measured | `10`, `51` |
| 13 | Cleanliness | no seams, stair-stepping or color fringes outside the lenses, no flicker when the size changes | – |
| 14 | Restraint | glass only on floating controls, at most one tint per group | `10`, `16` |

**Known limits of this implementation** (do not count as faults of the page): On 1× screens, arcs in the lens remain one pixel coarse. Corners are circular arcs, Apple's corners ease out more softly. The glass only refracts what lies within its surface; ambient light from outside and light that moves with the device's orientation are missing. It knows the tone only from `data-lg-bg`: clear glass on a wrongly declared background is not legible.

---

## Sources

- **[A1]** Apple, WWDC25 session 219 “Meet Liquid Glass”: https://developer.apple.com/videos/play/wwdc2025/219/
- **[A2]** Apple, WWDC25 session 356 “Get to know the new design system” (shapes, sheets): https://developer.apple.com/videos/play/wwdc2025/356/ and session 323 “Build a SwiftUI app with the new design” (sliders, switches and segments turn into glass during interaction): https://developer.apple.com/videos/play/wwdc2025/323/
- **[W1]** Safari 26.4 Release Notes: https://developer.apple.com/documentation/safari-release-notes/safari-26_4-release-notes
- **[W2]** WebKit, bug 314999: https://bugs.webkit.org/show_bug.cgi?id=314999
- **[A3]** Apple, Human Interface Guidelines, Materials: https://developer.apple.com/design/human-interface-guidelines/materials
- **[A4]** Session 323: a sheet becomes opaque at full height (link as above).
- Reference images and their origin: `../references/INDEX.md`; measurements on the Apple originals `a01`–`a39`: `../comparison/original-observations.md`. `90`–`93` and `32` are replicas, `13`, `14`, `94` are unverified; they only support details.

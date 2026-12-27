# Apple design rules for web interfaces

Reference for Design Language 2 (Liquid Glass + Apple Interface Design). The look of the glass is described in `../design-language-1-liquid-glass/DESIGN-LANGUAGE.md`; this document holds the rules of the interface. Sources retrieved on December 22, 2026, contents paraphrased.

**How statements are marked**
- **[Apple]** stated by Apple (HIG, “Adopting Liquid Glass”, WWDC25).
- **[observed]** seen in a depiction. Not used in this document: all statements come from text.
- **[derived]** our own transfer to the web, not from Apple.
- **⛔ Web** cannot be carried over; the alternative follows.

**Units:** Apple works in pt. For the web, 1 pt = 1 CSS px applies here **[derived]**.

**Source base:** `HIG/x` stands for `https://developer.apple.com/design/human-interface-guidelines/x`.

## 1. Design principles

The HIG names eight principles (reintroduced on June 8, 2026 according to the change log):

| Principle | Rule [Apple] | Test question [derived] |
|---|---|---|
| Purpose | Build something meaningful. Focus on the most important features. | What is this page for? |
| Agency | Let people act in their own way. Guided flows must be possible to leave, mistakes reversible. | Can I get back without losing anything? |
| Responsibility | Act in people's interest. Collect only what is necessary and explain it. | Is it clear what happens to the data? |
| Familiarity | Build on what is known. Things that are the same look and behave the same. | Does this behave as it does everywhere else? |
| Flexibility | Adapt to devices, inputs and abilities. Keep the context when the layout changes. | Does it work by keyboard, touch, screen reader? |
| Simplicity | Be clear. Every element earns its place. Simplicity is not minimalism. | What can go? |
| Craft | Pay attention to every detail and keep the interface up to date. | Are motion, wording and spacing right? |
| Delight | Make it human. Delight is not decoration and must not get in the way of the task. | Does the effect help or disturb? |

- Give clear feedback for every action and show when something is available. [Apple]

Source: HIG/design-principles

## 2. Layout

### 2.1 Hierarchy and grouping [Apple]
- Put the most important things at the top and on the leading side (reading direction).
- Align elements; indentation means subordination.
- Group with white space, shapes or separator lines.
- Reveal details step by step (disclosure, menus, subviews).
- Visibly separate controls from content: Liquid Glass plus a scroll edge effect instead of an opaque or semi-opaque surface beneath the controls.
- Extend full-bleed content to the edge, also beneath bars and sidebar. If the sidebar covers something important, mirror and blur the image edge beneath it (“background extension”). Text and controls lie above it and are not mirrored.

### 2.2 Adaptation and size classes
- Decide by available space, not by device type or orientation. [Apple]
- There are two size classes per direction: compact and regular. All combinations can occur. [Apple]
- Never change the set of features with the size, only how much of it is visible (e.g. the tab bar becomes a sidebar, the rest goes into the overflow menu). [Apple]
- Test the largest and the smallest layout first; plan for longer texts, right-to-left and large type. [Apple]
- With large type, stack elements that sit side by side; let rows grow in height; reduce columns. [Apple]
- Never change the aspect ratio of background images, scale them to fill. [Apple]
- Apple names no breakpoints. Set them according to the content and use container queries. [derived]

### 2.3 Margins, safe areas, grid
- Respect safe areas and system margins. [Apple] Web: `viewport-fit=cover` and `env(safe-area-inset-*)`. [derived]
- Limit text width for readability (the system's “readable guides”). [Apple] The HIG gives no number.
- **For iOS, iPadOS and macOS the HIG names no margins, no 8 pt grid and no number of columns.** Numbers for these are own decisions. [derived]
- There are fixed numbers for tvOS (60 pt top/bottom, 80 pt at the sides) and visionOS (centers of buttons at least 60 pt apart). [Apple] Not relevant for the web.
- macOS: nothing important at the bottom edge of the window. [Apple]

### 2.4 Concentric shapes [Apple]
- Three types of shape: **fixed** (constant radius), **capsule** (radius = half the height), **concentric** (radius = parent radius − padding).
- Nested corners share the same center. Inner corners that are too pointed or flared are an error.
- Phone: capsule with extra margin near the edge of the screen. Tablet/desktop: concentric with the window edge.
- Component with and without a container: concentric radius with a fixed fallback value.
- Center mathematically, correct optically where necessary.
- Dense desktop interfaces: small and medium controls as rounded rectangles, large and extra-large as capsules.
- Web: `--r-inner: calc(var(--r-outer) - var(--pad))`. [derived]

Sources: HIG/layout · https://developer.apple.com/videos/play/wwdc2025/356/ · https://developer.apple.com/documentation/technologyoverviews/adopting-liquid-glass

## 3. Typography

### 3.1 Typeface
- Apple system fonts: SF Pro (iOS, iPadOS, macOS, tvOS, visionOS), SF Compact (watchOS), SF Mono, New York (serif). [Apple]
- ⛔ Web: **do not embed or ship SF font files.** The license shown on developer.apple.com/fonts allows SF only for UI mockups for Apple systems and forbids embedding it in software or products. [Apple] Alternative: a system stack that uses the font installed on Apple devices [derived]:
  `font-family: -apple-system, BlinkMacSystemFont, system-ui, "Segoe UI", Roboto, sans-serif;`
  Serif: `ui-serif, Georgia, serif`; mono: `ui-monospace, Menlo, Consolas, monospace`.
- Use few font families. Your own brand font rather for headings, the system font for body text and small print. [Apple]
- Use Regular, Medium, Semibold, Bold. Avoid Ultralight, Thin, Light. [Apple]
- Typography in the new design: bolder and left-aligned in key moments (alerts, onboarding). [Apple]

### 3.2 Base sizes [Apple]

| Platform | Default | Minimum |
|---|---|---|
| iOS, iPadOS | 17 pt | 11 pt |
| macOS | 13 pt | 10 pt |
| tvOS | 29 pt | 23 pt |
| visionOS | 17 pt | 12 pt |
| watchOS | 16 pt | 12 pt |

### 3.3 Text styles iOS/iPadOS (“Large” setting, default)

Size, weight, line height, emphasized: [Apple]. Tracking: Apple's SF Pro table for the respective size.

| Style | Weight | pt | Line height | Emphasized | Tracking pt (1/1000 em) |
|---|---|---|---|---|---|
| Large Title | Regular | 34 | 41 | Bold | +0.40 (+12) |
| Title 1 | Regular | 28 | 34 | Bold | +0.38 (+14) |
| Title 2 | Regular | 22 | 28 | Bold | −0.26 (−12) |
| Title 3 | Regular | 20 | 25 | Semibold | −0.45 (−23) |
| Headline | Semibold | 17 | 22 | Semibold | −0.43 (−26) |
| Body | Regular | 17 | 22 | Semibold | −0.43 (−26) |
| Callout | Regular | 16 | 21 | Semibold | −0.31 (−20) |
| Subhead | Regular | 15 | 20 | Semibold | −0.23 (−16) |
| Footnote | Regular | 13 | 18 | Semibold | −0.08 (−6) |
| Caption 1 | Regular | 12 | 16 | Semibold | 0 (0) |
| Caption 2 | Regular | 11 | 13 | Semibold | +0.06 (+6) |

### 3.4 Text styles macOS

| Style | Weight | pt | Line height | Emphasized | Tracking pt |
|---|---|---|---|---|---|
| Large Title | Regular | 26 | 32 | Bold | +0.22 |
| Title 1 | Regular | 22 | 26 | Bold | −0.26 |
| Title 2 | Regular | 17 | 22 | Bold | −0.43 |
| Title 3 | Regular | 15 | 20 | Semibold | −0.23 |
| Headline | **Bold** | 13 | 16 | Heavy | −0.08 |
| Body | Regular | 13 | 16 | Semibold | −0.08 |
| Callout | Regular | 12 | 15 | Semibold | 0 |
| Subheadline | Regular | 11 | 14 | Semibold | +0.06 |
| Footnote | Regular | 10 | 13 | Semibold | +0.12 |
| Caption 1 | Regular | 10 | 13 | Medium | +0.12 |
| Caption 2 | Medium | 10 | 13 | Semibold | +0.12 |

- macOS does not support Dynamic Type. [Apple]

### 3.5 Dynamic Type (iOS)
Body per setting, size/line height [Apple]:

| xS | S | M | **L** | xL | xxL | xxxL | AX1 | AX2 | AX3 | AX4 | AX5 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 14/19 | 15/20 | 16/21 | **17/22** | 19/24 | 21/26 | 23/29 | 28/34 | 33/40 | 40/48 | 47/56 | 53/62 |

- Large Title ranges from 31 pt (xS) to 60 pt (AX5); Caption 2 from 11 pt to 40 pt. [Apple]
- Allow enlargement by at least 200% (watchOS 140%). [Apple]
- Scale meaningful icons too. With large type, truncate as little as possible; keep the order of the hierarchy. [Apple]
- Not everything has to grow equally (e.g. tab titles less than content). [Apple]
- Never use tight line spacing with three or more lines; use loose spacing for wide columns and long texts. [Apple]
- Web: sizes in `rem`, unitless line height, never lock zoom, check at 200%. On iOS Safari, `font: -apple-system-body` ties into Dynamic Type (test before use). [derived]
- Tracking: in running apps the system font adjusts it by itself; the tables are for mockups. [Apple] Web: never transfer SF values to Segoe UI or Roboto; set `letter-spacing` only after a visual check. [derived]

Sources: HIG/typography · HIG/accessibility · https://developer.apple.com/fonts/ · https://developer.apple.com/videos/play/wwdc2025/356/

## 4. Color

### 4.1 Rules [Apple]
- One color, one meaning. Never use the color for “tappable” for plain text as well.
- Never convey information through color alone: add text, shape or icon.
- Every custom color needs light, dark and an increased-contrast variant of each. Even single-mode apps supply light and dark so the glass can adapt.
- Use semantic colors according to their purpose (never the separator color as text, etc.).
- With colorful content: keep bars monochrome.
- Check cultural meanings.
- Do not hard-code system colors; the values are a reference and can change.
- Web: without a system API, store them as CSS tokens, maintainable in one place. [derived]

### 4.2 System colors (RGB) [Apple]

| Name | light | dark | light, incr. contrast | dark, incr. contrast |
|---|---|---|---|---|
| Red | 255 56 60 | 255 66 69 | 233 21 45 | 255 97 101 |
| Orange | 255 141 40 | 255 146 48 | 197 83 0 | 255 160 86 |
| Yellow | 255 204 0 | 255 214 0 | 161 106 0 | 254 223 67 |
| Green | 52 199 89 | 48 209 88 | 0 137 50 | 74 217 104 |
| Mint | 0 200 179 | 0 218 195 | 0 133 117 | 84 223 203 |
| Teal | 0 195 208 | 0 210 224 | 0 129 152 | 59 221 236 |
| Cyan | 0 192 232 | 60 211 254 | 0 126 174 | 109 217 255 |
| Blue | 0 136 255 | 0 145 255 | 30 110 244 | 92 184 255 |
| Indigo | 97 85 245 | 109 124 255 | 86 74 222 | 167 170 255 |
| Purple | 203 48 224 | 219 52 242 | 176 47 194 | 234 141 255 |
| Pink | 255 45 85 | 255 55 95 | 231 18 77 | 255 138 196 |
| Brown | 172 127 94 | 183 138 102 | 149 109 81 | 219 166 121 |

### 4.3 Grays iOS/iPadOS (RGB) [Apple]

| Name | light | dark | light, incr. contrast | dark, incr. contrast |
|---|---|---|---|---|
| Gray | 142 142 147 | 142 142 147 | 108 108 112 | 174 174 178 |
| Gray 2 | 174 174 178 | 99 99 102 | 142 142 147 | 124 124 128 |
| Gray 3 | 199 199 204 | 72 72 74 | 174 174 178 | 84 84 86 |
| Gray 4 | 209 209 214 | 58 58 60 | 188 188 192 | 68 68 70 |
| Gray 5 | 229 229 234 | 44 44 46 | 216 216 220 | 54 54 56 |
| Gray 6 | 242 242 247 | 28 28 30 | 235 235 240 | 36 36 38 |

### 4.4 Semantic roles [Apple]
- **Backgrounds iOS:** two sets, `system…` and `systemGrouped…` (for grouped lists), each with primary (view), secondary (group), tertiary (group within a group).
- **Foreground iOS:** label, secondary, tertiary, quaternary label; placeholder; separator (translucent), opaque separator; link.
- **macOS additionally, among others:** system accent color, window background, control colors, selection (active/inactive window), focus ring, grid and separator colors.
- macOS: the accent color chosen by the user replaces the app color (except with “multicolor”; sidebar icons with a fixed color keep it).
- **RGB values for these semantic colors are not in the HIG.** Web [derived]: create your own tokens `--label-1…4`, `--bg-1…3`, `--separator`, `--link`, choose the values yourself and measure contrast; `AccentColor`/`CanvasText` are possible system anchors.

### 4.5 Color on glass [Apple]
- Glass has no color of its own. Tint sparingly: status and main action.
- Main action: color the **background**, not the symbol or text. Do not tint several controls.
- Small elements (bars) switch between light and dark depending on what is beneath; symbols on them are monochrome. Large ones (sidebar) are more opaque.
- Brand color preferably in the content; it shines through the glass. At rest, content must not make the controls unreadable.

### 4.6 Contrast
- Apple's accessibility table (from WCAG AA, in the Accessibility Inspector): up to 17 pt **4.5:1**; 18 pt **3:1**; bold, any size, **3:1**. [Apple]
- Dark Mode: at least 4.5:1; for custom colors, especially small text, aim for **7:1**. [Apple]
- ⛔ Web: do not adopt Apple's 18 pt and bold thresholds as 18 px. Use WCAG: 3:1 only from 24 px or 18.66 px bold, otherwise 4.5:1; control boundaries 3:1. [derived, WCAG not opened here]
- If the default does not meet this, at least “increased contrast” must: `@media (prefers-contrast: more)`. [Apple / CSS derived]
- Images with a color profile; sRGB as the base, P3 for wide-gamut devices (`@media (color-gamut: p3)`). [Apple / CSS derived]

Sources: HIG/color · HIG/accessibility · HIG/dark-mode

## 5. Materials and Liquid Glass

- Two families of materials: **Liquid Glass** (functional layer: controls and navigation) and **standard materials** (structure within the content layer). [Apple]
- **No Liquid Glass in the content layer.** Exception: short-lived states of sliders and switches during interaction. [Apple]
- Use glass sparingly, only for the most important functional elements. [Apple]
- No glass on glass. On glass, only fills, transparency and vibrancy. [Apple]
- **Regular:** blurs and regulates brightness; for text-rich elements (alerts, sidebars, popovers) and anything with a legibility risk. Default. [Apple]
- **Clear:** only when (1) over media-rich content, (2) the content tolerates dimming, (3) symbols on it are bold and bright. Over a light background, consider a dark layer of **35%**. [Apple]
- Do not mix Regular and Clear. Clear does not adapt. [Apple]
- Scroll edge effect only behind floating elements, never as decoration; at most one per view (in split views one per column, same height). [Apple]
- Prefer the automatic style. “soft” is the usual one (especially iOS), “hard” for dense bars, text without glass and pinned table headers (especially macOS). Do not mix or stack styles. [Apple]
- Remove custom backgrounds and borders from bars, sheets, popovers; hierarchy comes from layout and grouping. [Apple]
- Do not crowd or overlap glass elements. Put related ones in a common container (they share the sampling region and can merge). [Apple]
- Standard materials (iOS): ultra-thin, thin, regular, thick. Thicker = more contrast, thinner = more context. Choose by purpose, not by color effect. No quaternary label on thin/ultra-thin. [Apple]
- Test with reduced transparency, increased contrast, reduced motion and the user's glass setting. [Apple]
- Web: `@media (prefers-reduced-transparency: reduce)` (not supported everywhere, so stay legible without it too); without `backdrop-filter` an opaque substitute surface. [derived]
- ⛔ Web: the system APIs (glassEffect, UIGlassEffect) do not exist; the recreation follows Design Language 1. [derived]

Sources: HIG/materials · HIG/color · HIG/scroll-views · https://developer.apple.com/videos/play/wwdc2025/219/ · https://developer.apple.com/videos/play/wwdc2025/323/ · https://developer.apple.com/documentation/technologyoverviews/adopting-liquid-glass

## 6. Dark Mode

- Follow the system setting. **No app-specific switch for the appearance.** [Apple] Web: `color-scheme: light dark` and `prefers-color-scheme`. If a switch is required: default to “System”. [derived]
- The automatic change during use must work too. [Apple]
- Dark is not an inversion: darker backgrounds, lighter foregrounds. [Apple]
- Two background levels: **base** (back) and **elevated** (lighter, for popovers, sheets, windows in front). [Apple]
- Additionally check Dark Mode with increased contrast and reduced transparency, individually and together. [Apple]
- Slightly darken white image backgrounds. Check icons and images in both modes, otherwise use separate variants (`<picture>`). [Apple / derived]
- Dark-only is right in rare cases (immersive media). [Apple]
- macOS “desktop tinting” (only with the graphite accent color): ⛔ Web, leave out. [Apple / derived]

Source: HIG/dark-mode

## 7. Icons, SF Symbols, app icons

### 7.1 Interface icons [Apple]
- Strongly simplified, familiar metaphor, one concept per icon.
- Consistent in size, detail, stroke width, perspective; weight matching the adjacent text.
- Center optically. Vector format (SVG/PDF). Text alternative for every icon.
- Text in an icon only if indispensable. No replicas of Apple hardware.
- Standard meanings (symbol names as a guide): search magnifying glass; share square with arrow up; delete trash can; close/cancel ×; done check mark; more ellipsis; add +; edit/rename pencil; compose square with pencil; filter three decreasing lines; account person in a circle.

### 7.2 SF Symbols
- 9 weights, 3 scales (small, medium, large); rendering modes monochrome, hierarchical, palette, multicolor; variants outline, fill, slash, enclosed. [Apple]
- Tab bar: filled variant; toolbar and lists: outline. A fill can indicate selection. [Apple]
- Animations (Appear, Bounce, Pulse, Replace, Wiggle, Breathe, Rotate, Draw and others) sparingly and only with a purpose. [Apple]
- Apple forbids symbols (including confusingly similar ones) in app icons, logos and trademark use. [Apple]
- ⛔ Web: **do not use SF Symbols in websites.** They are licensed for Apple platforms (full license text not opened here, treat this as a precaution). Alternative: a freely licensed SVG set (e.g. Lucide, Phosphor, Material Symbols; check the license yourself) or your own icons, not traced from SF. [derived]

### 7.3 App icons (applies to PWA/favicon by analogy)
- Layers: one background, one or more foreground layers; clear edges, a few filled, overlapping shapes. [Apple]
- Deliver square and unmasked; content centered. 1024×1024 px (iOS, iPadOS, macOS). [Apple]
- No built-in highlights, shadows, blurs; the system adds them. [Apple]
- Variants: default, dark, clear light/dark, tinted light/dark; the core motif stays the same. [Apple]
- No photos, screenshots or UI parts; text only if necessary. [Apple]
- ⛔ Web: the system effects do not exist. Static PNG/SVG; for manifest icons, observe the maskable safe zone. [derived]

Sources: HIG/icons · HIG/sf-symbols · HIG/app-icons · https://developer.apple.com/videos/play/wwdc2025/220/

## 8. Motion and feedback

### 8.1 Motion
- Move only with a purpose; short and precise. [Apple]
- Do not add animation to frequent interactions. [Apple]
- Never make people wait for the end of an animation; keep motion interruptible. [Apple]
- Motion follows the gesture and expectation (what comes from above leaves upward). [Apple]
- Never convey information through motion alone. [Apple]
- Glass reacts more strongly to touch, more subtly to the trackpad. [Apple]
- Glass appears by “materializing”; menus and dialogs grow out of their trigger. [Apple]
- Reduced motion: cut down on automatic and repeated motion (zoom, scaling, periphery), tighten springs, tie motion to the gesture, no depth animation, replace movement with a crossfade, do not animate into or out of blur. [Apple] Web: `prefers-reduced-motion`. [derived]
- **The HIG names no durations, curves or spring values.** [derived: mark your own values as such]

### 8.2 Feedback [Apple]
- Match the weight of the message to its importance: status passively near the object, data loss interrupting.
- Through several channels (color, text, sound, haptics, screen reader).
- Warn only about unexpected, irreversible loss.
- Confirm success only for important operations.
- Say why something does not work.
- Haptics: according to documented meaning, sparingly, can be turned off. ⛔ Web: iOS Safari offers no reliable haptics; solve it visually, `navigator.vibrate` only as an extra. [derived]
- Do not autoplay audio/video without a way to start/stop it; no controls that disappear after a time. [Apple]

Sources: HIG/motion · HIG/feedback · HIG/playing-haptics · HIG/accessibility · https://developer.apple.com/videos/play/wwdc2025/219/

## 9. Navigation and search

### 9.1 Tab bar
- Only for navigating between main areas, never for actions (those belong in the toolbar). [Apple]
- Keep it visible (except beneath modal views). Never disable or hide tabs; explain empty areas. [Apple]
- As few as possible; avoid overflow (“More”). If people can choose tabs themselves: at most five by default. [Apple]
- Short labels, one word if possible. Badges only for critical things. [Apple]
- iOS: floats at the bottom on glass, icon above text; may shrink while scrolling; search as its own tab at the trailing end. [Apple]
- iPadOS: at the top, can change into a sidebar. [Apple]
- Accessory bar (e.g. mini player) only for persistent things, never for page-specific actions such as “Checkout”. [Apple]

### 9.2 Sidebar [Apple]
- For many areas and wide surfaces; tab bar when space is short.
- At most two levels of hierarchy; deeper: an additional content column.
- Can be hidden, but not hidden by default; may collapse automatically in a narrow window.
- Floats as glass, inset; content runs beneath it or is mirrored.
- Nothing critical at the bottom.

### 9.3 Toolbar
- Only what is necessary; overflow/“More” menu for the rest. [Apple]
- At most about **three groups**; group by function and frequency. [Apple]
- Leading: Back, sidebar, title. Center: frequent controls. Trailing: important things, search, More, main action. [Apple]
- **One** prominent main action (Done, Send), trailing, separate and tinted. [Apple]
- Text and symbol actions not in the same glass group. [Apple]
- Symbols without their own border; text where no symbol is unambiguous (e.g. “Edit”, “Select”). [Apple]
- Titles under **15 characters**; not the app name. Standard symbols for Back and Close, without a word. [Apple]
- iOS: Large Title that becomes small while scrolling. [Apple]
- macOS: every toolbar command also in the menu bar. [Apple]

### 9.4 Search [Apple]
- If it is important it gets a fixed place; if possible **one** central search.
- The placeholder says what is searched; search field with magnifying glass and clear button.
- Search while typing if possible; show suggestions and recent searches; history can be deleted and respects privacy.
- Best results first; scope bar or tokens for filtering, start with a broad scope.
- iOS: as a tab, in the toolbar (at the bottom if possible) or inline above the list.
- iPad/Mac: trailing in the toolbar or at the top of the sidebar.
- With an on-screen keyboard only (iPad), do not focus the field automatically if the keyboard covers the view.

Sources: HIG/tab-bars · HIG/sidebars · HIG/toolbars · HIG/search-fields · HIG/searching · https://developer.apple.com/videos/play/wwdc2025/356/

## 10. Presentation

### 10.1 Modality [Apple]
- Only with a clear benefit; short and simple; no “app within the app”.
- Always obviously closable, with a title for the task.
- Ask before data is lost.
- Only one modal view at a time; never two alerts.

### 10.2 Sheet
- For a self-contained task in context; complex things in full screen or a new window. [Apple]
- Cancel at the top leading, Done trailing; never “Done” without Cancel or Back; never all three at once. [Apple]
- iOS detents: medium (about half) and large; show the grabber; allow swiping away, ask if there is unsaved data. [Apple]
- A half sheet floats inset with a larger radius; at full height it is more opaque and flush with the edge. Modal with dimming, parallel without. [Apple]
- Web: `<dialog>` with `showModal()`, return focus, support Escape. [derived]

### 10.3 Popover [Apple]
- Little content, a few related tasks; arrow pointing at the trigger, not covering it.
- Only one; never a popover from a popover; nothing above it except an alert.
- Clicking outside closes it; save the work when that happens.
- Never for warnings. In narrow views a sheet instead of a popover.

### 10.4 Alert [Apple]
- Rare; only important things that can be acted on. Not at launch, not merely for information, not for frequent deletions that can be undone.
- Title, optional text, at most **three buttons**. A specific title (not “Error”), preferably no more than two lines.
- Buttons of one or two words, verbs; “OK” only for pure information; avoid “Yes/No”; Cancel is called “Cancel”.
- Most likely choice and default: trailing (row) or top (stack). Cancel leading or bottom, never the default.
- Destructive style only for destruction that was not deliberately chosen; then always with Cancel.

### 10.5 Action sheet [Apple]
- For choices about an action the person triggered (instead of an alert or menu).
- Title on one line if possible; destructive choice at the top, Cancel at the bottom; avoid scrolling.
- In the new design it springs from the triggering element (specify the anchor) and leaves the rest usable.

### 10.6 Menus [Apple]
- Commands as verbs; title case in English; “…” when further input follows.
- Important things first; groups with separators.
- Gray out unavailable items in a normal menu, **hide them in a context menu**.
- Icons sparingly and unambiguous; all or none within a group.
- Submenus: one level if possible; from about five items consider a separate menu.
- Toggles in a menu: alternating label (“Show/Hide Map”) or check mark.
- Context menu: few items, about three groups, destructive at the end, no keyboard shortcuts; everything also reachable visibly.
- Pull-down (actions): at least three items; never hide all actions in it. Pop-up (one choice): flat list with a sensible default.

Sources: HIG/modality · HIG/sheets · HIG/popovers · HIG/alerts · HIG/action-sheets · HIG/menus · HIG/context-menus · HIG/pull-down-buttons · HIG/pop-up-buttons · https://developer.apple.com/documentation/technologyoverviews/adopting-liquid-glass

## 11. Controls

### 11.1 Buttons [Apple]
- Hit area as a general rule at least **44×44 pt** (limits in 13.1).
- Custom buttons need a pressed state.
- Prominent (filled in the accent color): **one or two** per view.
- Express preference through style, not size.
- Roles: normal, primary (responds to Return), cancel, destructive (red). Never make destructive actions primary.
- Text starts with a verb (“Add to Cart”; title case in English).
- If it takes time, a spinner in the button, with new text if needed (“Paying…”).
- New design: capsule shape for bordered buttons (macOS small/medium: rounded rectangle); styles glass and glass-prominent.

### 11.2 Switch, checkbox, radio [Apple]
- Switches only for on/off states. iOS: switch only in list rows; elsewhere a toggle button.
- State not recognizable by color alone. Green is the default; another color with sufficient contrast.
- macOS: checkbox for hierarchies (with a mixed state); radio for 2 to about 5 exclusive options, beyond that a pop-up.
- Web: `<input type="checkbox">` (with `role="switch"` if needed), `<input type="radio">`. [derived]

### 11.3 Segmented control [Apple]
- Closely related choices or subviews, not main areas.
- At most about 5–7 segments wide, about 5 on the iPhone.
- Equal width; only text or only images; nouns; do not mix actions and selection.

### 11.4 Slider and stepper [Apple]
- Minimum leading or at the bottom; fill up to the thumb.
- For large ranges, add a text field (and stepper).
- iOS: do not use a custom slider for volume. The thumb turns to glass during interaction.
- A stepper shows no value itself: value visible next to it. macOS: Shift-click optionally in larger steps.

### 11.5 Picker [Apple]
- For medium to long lists in a predictable order; short: menu; very long: list.
- Show it in context, do not change the view. A minute interval must divide 60 evenly.
- Date on iOS: compact, inline, wheels. Web: native `<input type="date|time">`, `<select>`. [derived]

### 11.6 Text fields and data entry [Apple]
- For short input; multi-line: text area.
- A visible label in addition to the placeholder; errors directly at the field.
- Field width matches the expected length; stack fields evenly; logical tab order.
- Validate immediately or at a suitable time (email on leaving the field; username/password before that).
- Suitable keyboard; clear button trailing (iOS); password hidden and never prefilled.
- Choosing instead of typing, prefill existing data, allow pasting and drag and drop.
- Enable “Next” only when the required information is there.
- Web: `type`, `inputmode`, `autocomplete`, `<label>`; do not block password managers. [derived]

Sources: HIG/buttons · HIG/toggles · HIG/segmented-controls · HIG/sliders · HIG/steppers · HIG/pickers · HIG/text-fields · HIG/entering-data

## 12. Lists, tables, scrolling, columns, windows

- Lists for text; very uneven or image-heavy content as a grid/collection. [Apple]
- Concise row text; truncate in the middle if needed. Column headers as nouns without a final period. [Apple]
- Navigation list: the selection stays highlighted. Option list: highlight briefly, then check mark. [Apple]
- Chevron = navigate deeper; info button = details only. [Apple]
- New design: taller rows and more padding, larger section radii, section titles in title case instead of ALL CAPS. Apple gives no values. [Apple]
- macOS: columns sortable and resizable; alternating rows in wide tables; hierarchies as an outline. [Apple]
- Scrolling: do not replace default behavior; hint that there is more; no nested scroll areas in the same direction; scroll automatically only as far as necessary. [Apple]
- Split view: selection highlighted in every column; only with enough width; minimum/maximum widths; hidden columns can be restored. macOS divider 1 pt. [Apple]
- Window/viewport: support every size continuously; no imitated window frames; new windows not as the default. [Apple] Web: no fake traffic-light buttons. [derived]
- After a restart, restore the last state including the scroll position. [Apple]

Sources: HIG/lists-and-tables · HIG/scroll-views · HIG/split-views · HIG/windows · HIG/launching · https://developer.apple.com/documentation/technologyoverviews/adopting-liquid-glass

## 13. Input

### 13.1 Sizes and spacing [Apple]

| Platform | Default | Minimum |
|---|---|---|
| iOS, iPadOS | 44×44 pt | 28×28 pt |
| macOS | 28×28 pt | 20×20 pt |
| tvOS | 66×66 pt | 56×56 pt |
| visionOS | 60×60 pt | 28×28 pt |
| watchOS | 44×44 pt | 28×28 pt |

- Spacing is as important as size: about **12 pt** around bordered, about **24 pt** around borderless elements.
- Web: touch targets 44×44 px; smaller only with pure pointer input (`@media (pointer: fine)`). For touch, enlarge the hit area, not necessarily what is visible. [derived, the latter stated by Apple for macOS]

### 13.2 Gestures
- Standard gestures keep their meaning (tap, swipe, drag, hold, double-tap, zoom, rotate). [Apple]
- Every gesture needs a visible alternative; custom gestures only as an addition, easy to discover. [Apple]
- React immediately and show the result already during the gesture. [Apple]
- Do not conflict with system gestures. Web: do not claim swiping from the edge (browser back). [Apple / derived]

### 13.3 Pointer
- iPadOS effects: **highlight** (controls in a glass group), **lift** (single glass control), **hover** (large things: tint, scale, shadow). [Apple]
- Scale only where nothing is crowded (no table rows); never a shadow without scaling. [Apple]
- No purely decorative pointer effects, no instructional text at the pointer. [Apple]
- Cursor: arrow by default, I-beam for text, hand (pointing) for links, resize cursors at edges. [Apple] Web: in Apple style, buttons keep `cursor: default`; web habit allows `pointer`, document the decision. [derived]
- Hover effects behind `@media (hover: hover)`; anything visible only on hover needs a touch and keyboard path. [derived]

### 13.4 Keyboard and focus
- Everything must be reachable by keyboard (Full Keyboard Access). [Apple]
- iPadOS/macOS: focus ring for text and search fields, row highlighting in lists (accent color, white text; gray without focus). [Apple]
- Never move focus without a user action. Order = reading direction; Tab between groups, arrows within. [Apple]
- ⛔ Web: Apple's separation “in iPadOS/macOS Tab only reaches content, controls go through Full Keyboard Access” does not apply. On the web every control must be focusable, with a visible `:focus-visible`. [derived]
- Do not reinterpret standard shortcuts (⌘C/V/X/Z/A/F/S/P/W/Q, ⌘, settings, Esc cancel). Custom ones only for frequent actions; Command as the main key, avoid Control; order Control, Option, Shift, Command. [Apple] Web: never override browser shortcuts, outside macOS Ctrl instead of ⌘. [derived]

Sources: HIG/accessibility · HIG/buttons · HIG/gestures · HIG/pointing-devices · HIG/focus-and-selection · HIG/keyboards

## 14. Accessibility

- [Apple] No single sensory channel alone: combine text, shape, sound, haptics.
- [Apple] Use system colors; check contrast in light and dark (4.6).
- [Apple] Describe every element for VoiceOver; informative images with a description, hide decorative ones.
- [Apple] Audio/video: subtitles, transcripts, audio description; flashing effects can be turned off.
- [Apple] Support simple gestures, alternatives, Voice Control and Switch Control.
- [Apple] Avoid elements that disappear after a time; close through an action.
- [Apple] Make values and descriptions accessible in charts.
- [Apple] Right-to-left: mirror layout, navigation arrows, progress and sliders; not photos, logos or the digit order of a number.
- [Apple] Language: plain, without colloquialisms and unnecessary gender references; careful with humor.
- [derived] Web: semantic HTML before ARIA; `alt`; landmarks; `lang`; logical CSS properties (`margin-inline-start`); messages via `aria-live`.

Sources: HIG/accessibility · HIG/voiceover · HIG/right-to-left · HIG/inclusion · HIG/charting-data

## 15. Writing (UX texts) [Apple]

- Define a voice, adapt the tone to the situation; a fixed list of terms.
- Check every word; most important first.
- Buttons and links with verbs; never “Click here”.
- “My/Your” sparingly and consistently. **Avoid “we” in error messages** (“Content couldn't be loaded”).
- Match the device: “tap” with touch, “click” with a mouse.
- Errors: close to the problem, without blame, with a solution (“Choose at least 8 characters”); no “Oops”.
- Empty states: say what to do, with a button; no crucial information only there.
- Multi-step: start “Get Started”, then consistently “Next”, end “Done”.
- Settings: name them practically; describe what happens when “on”; link directly instead of describing the path.
- Tooltips: at most about 60–75 characters, with a verb, sentence case, do not repeat control names.
- Consistent capitalization per element type. In English, Apple uses title case for buttons, menus, alert buttons. Languages without title case follow their normal spelling rules. [derived]

Sources: HIG/writing · HIG/alerts · HIG/menus · HIG/offering-help · HIG/inclusion

## 16. Privacy, launch, onboarding, accounts [Apple]

- Only necessary data; ask for permission when the feature is used, not at launch (unless indispensable).
- State the purpose in a short, active, specific sentence with a period.
- Your own pre-permission notice: **one** button (“Continue”) that opens the system dialog; do not call it “Allow”, do not make the notice dismissible (applies to Apple's permission dialogs). Never lead up to tracking manipulatively.
- Web: request location, camera, notifications only after a user action. [derived]
- Launch: show something immediately; launch screen almost like the first page, without text or advertising.
- Onboarding: optional, short, interactive; contextual tips are better; do not show skipped material again, but keep it findable; no request for ratings/purchases before people have experienced the app.
- Tips: one or two sentences; more than three steps is too complex.
- An account only if necessary, sign-in as late as possible; prefer passkeys; name the method.
- If you offer accounts, you must also make deleting them easy.

Sources: HIG/privacy · HIG/onboarding · HIG/launching · HIG/offering-help · HIG/managing-accounts

## 17. Loading, status, notifications, settings, undo

### 17.1 Loading and progress [Apple]
- Show something immediately (placeholders), load in the background, do not block interaction.
- Duration known: determinate progress; otherwise a spinner; switch as soon as it is known. Do not switch from circle to bar.
- Progress evenly and honestly; explain a standstill.
- Fixed place; no empty words such as “Loading”; spinner without a label; offer Cancel/Pause.
- Pull to refresh does not replace automatic refreshing.

### 17.2 Notifications [Apple]
- Only with consent; short, valuable, not duplicated; no sensitive data.
- Title without a final period, text in full sentences; no app name.
- Levels: Passive, Active (default), Time Sensitive (now or within an hour), Critical (special approval).
- At most four actions. Marketing only with explicit opt-in and the option to turn it off, never “Time Sensitive”.
- Badge only for the number of unread notifications.
- Errors as an alert, not as a notification.

### 17.3 Settings and undo [Apple]
- Good defaults, few options; task-related options directly in the view.
- No duplicates of system settings. ⌘+comma opens settings.
- Undo several times, name the action (“Undo Delete”), make the result visible. Make destructive actions undoable instead of asking.

Sources: HIG/loading · HIG/progress-indicators · HIG/notifications · HIG/managing-notifications · HIG/settings · HIG/undo-and-redo · HIG/alerts

## 18. Platform differences that matter for the web

| Topic | iOS [Apple] | iPadOS [Apple] | macOS [Apple] | Consequence for the web [derived] |
|---|---|---|---|---|
| Base font size / minimum | 17 / 11 | 17 / 11 | 13 / 10 | body text 16–17 px; dense desktop tools from 13 px |
| Target size default / min. | 44 / 28 | 44 / 28 | 28 / 20 | switch by `pointer` |
| Main navigation | tab bar at the bottom | tab bar at the top / sidebar | sidebar, menu bar | narrow at the bottom, wide at the side |
| Search | tab, toolbar at the bottom, inline | toolbar trailing / sidebar | like iPad | likewise |
| Modal | sheet (detents) | centered sheet, popover | sheet on the window, panel, window | bottom sheet ↔ centered dialog |
| Input | touch | touch, keyboard, pointer, pencil | keyboard, pointer (touch secondary) | support all three |
| Shape of small controls | capsule | capsule | rounded rectangle (mini–medium) | density levels |
| Dynamic Type | yes | yes | no | always zoomable on the web |

- macOS: less nesting, less modality, greater density, customizable windows and toolbars. [Apple]
- iOS: few controls, important things reachable in the middle/bottom, swipe back. [Apple]

Sources: HIG/designing-for-ios · HIG/designing-for-ipados · HIG/designing-for-macos · HIG/typography · HIG/accessibility

## 19. What cannot be carried over, and what to use instead

| Apple | Reason | Alternative [derived] |
|---|---|---|
| Embedding SF fonts | license | system stack |
| SF Symbols | license (Apple platforms) | freely licensed SVG set |
| Apple logo, hardware images, trademarks | trademark law | your own brand, neutral devices |
| Native glass APIs | Apple frameworks only | Design Language 1 |
| Dynamic Type API, size classes | system API | `rem`, zoom, media/container queries |
| Semantic system colors | system API | CSS tokens, measure contrast |
| Haptics, menu bar, Force Click, spring loading | hardware/OS | visual feedback, visible menus |
| App icon system effects | OS | static icons |
| tvOS, watchOS, visionOS specifics | different device | leave out |

## 20. Contradictions and gaps in the sources

- **44 pt is not an absolute minimum:** HIG/buttons names 44×44 as a general rule, HIG/accessibility 28×28 as the iOS minimum (44 as the default). On the web: 44 for touch.
- **Contrast:** Apple's thresholds (18 pt, bold at any size) are worded more loosely than WCAG “large text”; HIG/dark-mode demands more (7:1 as a goal).
- **Action sheet:** HIG/action-sheets still speaks of Cancel “at the bottom”; “Adopting Liquid Glass” anchors the sheet to the trigger.
- **Menu icons:** HIG/menus says “sparingly”, the new design gives common menu actions icons and WWDC356 recommends symbols where they help. Solution: only unambiguous ones, consistent within a group.
- **Pointer effect and cursor:** The cursor recommendation for buttons on the web is not from Apple.
- **Missing numbers:** iOS/macOS margins, grid, corner radii of controls, row and bar heights (iOS), animation durations, spring values, blur radii, shadows, semantic label/background colors. Mark these as own decisions in Design Language 2.
- **SF Symbols:** The restriction to Apple platforms does not appear in any text that was opened; only the ban in app icons, logos and trademarks is documented. The SF font license on the fonts page still names “iOS, OS X, tvOS” (watchOS separately).
- Only partly evaluated or not at all: HIG pages on technologies (Apple Pay, Wallet and others), system experiences (widgets, Live Activities), games and the menu bar page.
- Not checked: Apple Design Resources (Figma/Sketch templates) with dimensions; www.apple.com (blocked).

## The 25 most important rules

1. Content first: every element earns its place. [Apple]
2. Liquid Glass only for navigation and controls, never for the content layer; sparingly. [Apple]
3. No glass on glass; do not mix Regular and Clear. [Apple]
4. Clear only over media with bright, bold symbols; over light content consider 35% dimming. [Apple]
5. No custom bar backgrounds; scroll edge effect instead of a dividing surface, one per view. [Apple]
6. Concentric corners: inner = outer − gap; capsule = half the height. [Apple]
7. Color sparingly: one tinted main action, color the surface instead of the symbol. [Apple]
8. One color, one meaning; never information through color alone. [Apple]
9. Semantic color tokens with light, dark and increased contrast. [Apple]
10. Contrast at least 4.5:1, aim for 7:1 for small custom colors. [Apple]
11. Follow the system mode, no light/dark switch of your own. [Apple]
12. System stack instead of embedded SF; no SF Symbols on the web. [Apple/derived]
13. Body 17 pt (mobile) or 13 pt (dense, desktop), never below 11 or 10 pt; no thin cuts. [Apple]
14. Text can be enlarged to 200%; the layout wraps instead of truncating. [Apple]
15. Touch targets 44×44; spacing about 12 (bordered) or 24 (borderless). [Apple]
16. Adapt by space, not by device; the set of features stays the same. [Apple]
17. The tab bar navigates, the toolbar acts; never hide tabs. [Apple]
18. Toolbar: at most three groups, one main action trailing, text and symbol separate. [Apple]
19. Alerts are rare, at most three buttons with verbs; never a destructive default. [Apple]
20. One modal view at a time, always with a way out; ask before data is lost. [Apple]
21. Undo instead of confirmation for frequent actions. [Apple]
22. Motion short, purposeful, interruptible; respect reduced motion. [Apple]
23. Everything operable by keyboard and screen reader; every gesture has a visible alternative. [Apple]
24. Clear texts: a verb on the button, errors in place with a solution, no “we”. [Apple]
25. Show something immediately, report progress honestly, ask for permissions only at the time of use. [Apple]

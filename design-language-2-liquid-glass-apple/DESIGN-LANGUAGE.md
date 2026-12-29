# Design Language 2: Liquid Glass + Apple Interface Design

A complete design language for apps and websites in the browser. It combines the glass material from Design Language 1 with Apple's rules for layout, type, navigation, interaction and text. If you build with it, this folder is all you need.

**How statements are marked**
- **[Apple]** stated by Apple. Evidence and links are in `../apple-design-rules/APPLE-DESIGN-RULES.md`.
- **[derived]** an Apple rule carried over to the web.
- **[own decision]**, in tables **[E]**: not prescribed by Apple, defined here.

If a mark applies to a whole table or list, it stands above it. **Numbers without [Apple] are never Apple values.** 1 pt = 1 CSS px [derived].

| File | Purpose |
|---|---|
| `liquid-glass.css`, `liquid-glass.js` | the material, an unchanged copy from Design Language 1. Never edit it here, only copy it again |
| `apple-interface.css` | this language: tokens, scaffold, components, all adjustments to the material |
| `example.html` | a working app, “Fieldbook”, showing behavior and interplay |
| `ridge.jpg`, `meadow.jpg`, `IMAGE-CREDITS.md` | header image, thumbnails of the finds (both CC0) and credits |

## 0. Quick start
```html
<!doctype html><html lang="en"><head>
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<link rel="stylesheet" href="liquid-glass.css">
<link rel="stylesheet" href="apple-interface.css">   <!-- always after it -->
<style>:root { --accent: #a84600; --accent-fill: #b84c00; --accent-glass: #6e2c00; --accent-glass-dark: #ffcfa8; }</style>
</head><body>
<aside class="ui-sidebar"><div class="lg ui-panel">…</div></aside>      <!-- from 800 px -->
<header class="ui-toolbar"><div>leading</div><div class="ui-toolbar-title"></div><div>trailing</div></header>
<div class="ui-edge" aria-hidden="true"></div>
<main class="ui-main"><section>
  <div class="ui-bleed" data-lg-bg="busy">photo, map …</div>            <!-- optional, runs beneath everything -->
  <div class="ui-column">…</div>
</section></main>
<div class="ui-dock"><div class="ui-tabbar">…</div></div>                <!-- below 800 px -->
<script src="liquid-glass.js"></script></body></html>
```

**Order when designing:** (1) The purpose of the view in one sentence. (2) Arrange the content without any glass until it works on its own. (3) Lay navigation and actions over it as glass. (4) States: empty, loading, error, long, 200% text. (5) Dark, contrast, keyboard. (6) Checklist, chapter 18.

## 1. Principles
1. **The content is the interface.** Glass carries only what you need to move and act. [Apple]
2. **Every element earns its place.** Simple means clear, not empty. [Apple]
3. **Things that are the same look and behave the same.** Known patterns before own inventions. [Apple]
4. **Hierarchy through position, size and white space**, not through borders, color and effects. [derived]
5. **People are in control.** Everything can be left and, where possible, undone. [Apple]
6. **Space decides, not the device.** The set of features stays the same at every width. [Apple]
7. **One color, one meaning.** [Apple]
8. **Care is visible**: radii share centers, edges line up, texts say something. [Apple: Craft; form derived]

## 2. Two layers
```
 ┌ Glass layer ──────────── navigation, actions, presentation    .lg
 │  Scroll edge ─────────── dissolves content under the toolbar  .ui-edge
 └ Content layer ────────── everything people came for           .ui-list .ui-card .ui-btn …
```

**Basic rule [Apple]:** Liquid Glass belongs to the functional layer. It has no place in the content layer, except in the thumb of sliders and switches during interaction.

| Element | Glass? | Variant | Implementation |
|---|---|---|---|
| Tab bar, search button, search field at the bottom | yes | regular | `.lg.lg-tabs`, `.lg.lg-icon`, `.lg.ui-search` |
| Sidebar | yes | regular, more opaque | `.lg.ui-panel` |
| Toolbar buttons and groups | yes | regular; main action tinted | `.lg.ui-group`, `data-lg="tint"` |
| Accessory bar (hike in progress, playback), message with Undo | yes | regular | `.lg.ui-accessory` |
| Menu, popover, action sheet | yes | regular, large | `.lg.lg-menu` + `data-lg-menu` |
| Sheet, alert | yes | regular, slightly denser | `.lg.ui-sheet`, `.lg.ui-alert` |
| Controls over running film or full-screen photo | yes | clear + dimming | `data-lg="clear" data-lg-dim` |
| Switch, slider, segment | only while dragging | lens | `.lg-switch`, `.lg-slider`, `.lg-seg` |
| Lists, cards, tables, articles, form groups | **no** | – | `--bg-2` |
| Buttons in the content | **no** | – | `.ui-btn` |
| Page background, header image, badges, stat fields | **no** | – | – |
| Buttons **on** a sheet, menu or bar | **no** | – | flat fill `--fill-1` or `--lg-sel` |

**Additional rules**
- No glass on glass. [Apple] This means components on the same surface. A menu growing out of a sheet is a new layer **above** it and remains allowed. [derived]
- Never mix Regular and Clear in one view. [Apple]
- Clear only when all three apply: media underneath, dimming tolerable, symbols bright and bold. Over a light background 35% black. [Apple]
- At most 6 glass bodies at the same time (toolbar 2–3, bottom 2–4 or sidebar). Menus and dialogs do not count. [own decision]
- Bars get **no** continuous background and no separator line. [Apple]
- **There must be something under glass that it can refract.** Let the header image run beneath bar and sidebar; on empty pages a quiet motif of the app carries the background (contour lines in the example, `.relief`), never an arbitrary color gradient. [own decision]
- The larger the surface and the more text, the more opaque. [Apple] But as clear as legibility allows: the background stays recognizable everywhere. **It is the same glass as in Design Language 1**: same refraction, same edge, no milkiness of its own. An even, thin tone is added only where there is text. Values light / dark [own decision]: button 20 / 16%, bar 24 / 28%, accessory bar and sidebar 34 / 30–34%, menu 38 / 27% (blur 1 px, unchanged from Design Language 1), sheet and alert 46% (blur 3 px, otherwise at most 2 px), groups in the sheet 40% white (dark: gray 24%), tinted 0% (tinted glass, see Design Language 1, chapter 3). Over a light, empty background, the hairline, specular edge, inner shadow and drop shadow show the glass, not a white surface. If the contrast is not enough: first change the tone (`data-lg-bg`), then symbol color and halo, then the **background** (do not darken the header image beneath the light sidebar), and the fill last. Gray text on glass is stronger than in the content: sidebar in full ink, sheet and alert `#424248` / `#c6c6cc`.

## 3. Layout
### 3.1 Spacing [own decision]
Apple specifies neither a grid nor margins for iOS and macOS. Here a 4 px step applies:

| Token | px | For |
|---|---|---|
| `--s1` | 4 | symbol and number, inner padding of the tab bar |
| `--s2` | 8 | card to image, glass to glass at the bottom |
| `--s3` | 12 | symbol to text, toolbar groups, heading to content |
| `--s4` | 16 | row padding, sheet padding |
| `--s5` | 20 | card spacing, alert padding |
| `--s6` | 24 | around borderless targets |
| `--s8` | 32 | between sections |

Proximity shows what belongs together: the space **between** groups is at least twice as large as the space **within** a group.

### 3.2 Widths [own decision]
| Range | Navigation | Page margin | Content |
|---|---|---|---|
| < 800 px (compact) | tab bar at the bottom, max. 420 px | 16 px | one column, cards as a shelf with the next card peeking in |
| 800–1099 px | sidebar 228 px wide | 32 px | grid, 1–2 columns |
| ≥ 1100 px | sidebar 252 px wide | 32 px | grid, column at most 1040 px |

- Cards distribute themselves: `repeat(auto-fill, minmax(264px, 1fr))`. No breakpoint per component needed.
- Components in columns of varying width use container queries instead of further breakpoints.
- Body text at most `65ch`. Forms and settings at most 640 px.
- Test widths: 320, 390, 700, 800, 1280, 1920.
- Content ends 150 px before the end of the page, so the last row never gets stuck under the bar.

### 3.3 Full bleed
- Images and maps run to all edges, also **beneath** toolbar and sidebar. [Apple] → `.ui-bleed` outside `.ui-column`.
- Text in the header image sits in a `.ui-column`, so it is next to the sidebar. What matters in the image lies to the right of it (`object-position`).
- White text on a photo needs a drawn gradient in the image (top and bottom), not glass behind it. Then measure.
- `min-height` instead of `height`, otherwise large text gets cut off.
- `env(safe-area-inset-*)` is in `--safe-t`, `--safe-b`. Don't forget `viewport-fit=cover`.

### 3.4 Radii
**Concentric [Apple], without exception: inner radius + gap = outer radius.** The gap is the same on all sides of the corner; radii appear in the CSS as `calc(outer − gap)`, never as a second number. If there is a round button in the corner, it determines the outer radius (half its height + gap). **Capsule [Apple]:** half the height. The numbers are [own decision]:

| Outer | Radius | Gap | Inner | Radius |
|---|---|---|---|---|
| Sheet | 38 | 16 | round button 44 px, group in the sheet | 22 |
| Alert | 39 | 16 | buttons 46 px | 23 |
| Sidebar | 28 | 12 | row, search field, hide button | 16 |
| Menu | 26 | 10 | row | 16 |
| Card | 24 | 8 | image | 16 |
| Group/list | 24 | 10 | thumbnail 48 px | 14 |
| Tab bar | 31 | 4 | selection | 27 |
| Segment | 22 | 4 | thumb | 18 |
| Accessory bar | 26 | 6 | button 40 px | 20 |
| Search field in the bar | 31 | 15 | clear button 32 px | 16 |
| Switch track | 14 | 2 | thumb | 12 |

If the result is smaller than 6 px, use an inner radius of 6 px or increase the gap. A capsule that is not next to a corner stays a capsule. Focus rings follow the same rule: the ring in a form field is inset by 4 px, so its radius is − 4.

## 4. Type
**Font family:** SF Pro Display for all styles. [requirement for this language; Apple itself uses SF Pro Text below 20 pt]

```css
--font: "SF Pro Display", -apple-system, BlinkMacSystemFont, "SF Pro Text", Inter, system-ui,
        "Segoe UI Variable Display", "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
```

| Device | What appears |
|---|---|
| Mac, iPhone, iPad | SF Pro: the installed “SF Pro Display”, otherwise the system font (same family, Display cut used automatically at large sizes) |
| Windows, Android, Linux without SF | Inter if installed (closest in metrics), otherwise Segoe UI or Roboto. The layout tolerates this: no fixed text widths, lines may wrap |
| Windows with SF Pro installed | SF Pro Display. This would take the “SF Pro” package from https://developer.apple.com/fonts, using “SF Pro Display” in Regular, Medium, Semibold and Bold |

**Limits of the license [Apple]** (license text on the same page): The font is intended only for designing interfaces that run on Apple systems, and only for registered developers. Use for other operating systems and for website content is excluded, as are embedding and serving it over a network. Installing it on Windows is technically possible, but not covered for a website like this. That is why only the **name** of the font appears here: no `@font-face`, no file, no download. If you need the same appearance on every device, ship Inter (SIL Open Font License).

Phone values = Apple's iOS text styles, “Large” setting [Apple]. Desktop values with pointer input from 800 px [own decision], deliberately between iOS 17 and macOS 13:

| Style | Token | Phone px/line | Desktop | Weight | For |
|---|---|---|---|---|---|
| Large Title | `--t-large` | 34/41 | 34/41 | 700 | title of the view, exactly one |
| Title 1 | `--t-title1` | 28/34 | 28/34 | 700 | header image |
| Title 2 | `--t-title2` | 22/28 | 22/28 | 700 | section |
| Title 3 | `--t-title3` | 20/25 | 20/25 | 600 | key figure, empty state |
| Headline | `--t-headline` | 17/22 | 15/20 | 600 | row and card titles, toolbar title |
| Body | `--t-body` | 17/22 | 15/20 | 400 | rows, buttons (600), fields |
| Reading | `--t-read` | 17/25.5 | same | 400 | paragraphs of three lines or more [own decision] |
| Callout | `--t-callout` | 16/21 | same | 400 | text in the header image |
| Subhead | `--t-subhead` | 15/20 | same | 400 | second line, alert text |
| Footnote | `--t-footnote` | 13/18 | same | 400 | note below groups |
| Caption | `--t-caption` | 12/16 | same | 500 | section in the sidebar |
| Tab title | in the material | 11/13 | – | 600 | tab bar only |

- Titles in the emphasized cuts (Bold, Semibold) [offered by Apple; the choice is an own decision]. Never Light or thinner. [Apple]
- Never below 11 px. [Apple: iOS minimum]
- At most four styles in one view. More looks restless. [own decision]
- **Do not set letter spacing.** Apple's tracking applies only to SF and is applied automatically with the system font. A manually installed SF Pro Display runs slightly tighter below 20 px; that stays as it is, because a correction would also change all substitute fonts. [derived]
- Numbers in columns and running times: `.ui-num` (tabular figures).
- Everything in `rem`. At 200% text size wrap, do not truncate; `hyphens: auto` needs the correct `lang`. [Apple goal 200%, implementation derived]
- Input fields at least 16 px, otherwise iOS Safari zooms the page. [derived]
- A brand font of your own at most for Large Title to Title 2; everything else stays in the system font. [Apple recommends this in essence]

## 5. Color
### 5.1 Tokens
Apple publishes roles for labels and backgrounds, but no values. Values are [own decision] unless noted. Contrast measured against `--bg-2` / `--bg-1`.

| Token | Role | light | Contrast | dark | Contrast |
|---|---|---|---|---|---|
| `--bg-1` | view | `#f2f2f7` (= Gray 6 [Apple]) | | `#000` | |
| `--bg-2` | group, card | `#fff` | | `#1c1c1e` (= Gray 6 [Apple]) | |
| `--bg-3` | group within a group | `#f2f2f7` | | `#2c2c2e` (= Gray 5 [Apple]) | |
| `--label-1` | text | `#0b0b0d` | 19 / 17 | `#fff` | 17 / 21 |
| `--label-2` | second line, value | `#56565c` | 7.3 / 6.5 | `#aeaeb4` | 7.7 / 9.5 |
| `--label-3` | placeholder, empty-state symbol | `#68686d` | 5.5 / 5.0 | `#98989e` | 5.9 / 7.3 |
| `--fill-1`, `--fill-2` | flat control surface, pressed | gray 12 / 20% | | gray 26 / 40% | |
| `--separator` | separator lines only, never text | 20% | | 36% | |
| `--edge` | outline of a control | 55% | ≥ 3 | 75% | ≥ 3 |
| `--accent` | text and symbols you can tap | `#0a55c4` | 6.8 / 6.1 | `#5cb8ff` | 7.9 / 9.8 |
| `--accent-fill` | surface of the main action | `#175fd6` | white 5.8 | `#175fd6` | white 5.8 |
| `--accent-glass(-dark)` | selection on glass | `#003a94` | measure on glass | `#a5deff` | measure on glass |
| `--danger` | destructive text | `#c4122a` | 6.1 / 5.4 | `#ff7a7d` | 5.5 on `--bg-3` |
| (`.lg-menu .danger`) | destructive row on glass, 600 | `#7c0012` on white 30% | measured ≥ 5.0 | `#ff8f91` | measured ≥ 4.7 |
| `--danger-fill` | destructive button | `#d4142e` | white 5.3 | same | |
| `--success`, `--warning` | status, always with a word or symbol | `#007a2c`, `#8f5e00` | ≥ 4.9 | `#4ad968`, `#ffd60a` | |

`prefers-contrast: more` has its own, stronger values for light **and** dark. [Apple requires variants]

### 5.2 Rules
- **Accent = tappable or selected.** Never as decoration and never for plain text. [Apple]
- Exactly **one** tinted glass action per view. The surface is colored, the symbol stays white. [Apple]
- In addition at most one filled action in the content (“Start hike”). [Apple: one or two prominent buttons]
- Everything else on glass is monochrome. [Apple]
- Never color alone: status carries a word or symbol, selection additionally surface and font weight. [Apple / derived]
- Own accent: set four values (`--accent`, `--accent-fill`, `--accent-glass`, `--accent-glass-dark`), plus dark and contrast. Check: white on `--accent-fill` ≥ 5:1 (tinted glass multiplies the background with this color and never gets brighter than it), text ≥ 4.5:1. Keep a distance from red.
- Green on the switch stays green. [Apple: default]

### 5.3 Dark
- `color-scheme: light dark`, no toggle of your own. [Apple: follow the system]
- Dark is not a negative. In front means lighter: `#000` → `#1c1c1e` → `#2c2c2e`. [Apple: principle, steps own decision]
- Header photos at about 72% brightness. [own decision] Maps and illustrations get their own dark colors through tokens.
- Shadow contributes nothing on black. The specular edge of the glass takes over.
- If the system changes during use, all glasses follow by themselves, including large ones. While scrolling, large ones do not flip.

- Declare areas with a tone of their own: `data-lg-bg="dark busy"` for areas that are always dark; a dark header image declares itself this way only to the right of the sidebar and only as long as the light scroll edge does not lie over it (`#hero .deep` in the example); just `"busy"` if the area follows the system.

## 6. Symbols
- **No SF Symbols on the web.** A precaution, since the license is geared to Apple platforms. [derived]
- Replacement: your own SVGs as in `example.html` or a freely licensed set, e.g. Lucide, Phosphor or Material Symbols. Check the license yourself, use only **one** set, and trace nothing from SF.
- Construction [own decision]: 24 grid, 1.8 stroke, round caps, displayed at 22 px (tab bar 24 px), `currentColor`. Class `.ui-icon`.
- Tab bar filled or heavier; sidebar, toolbar and lists as outlines. [Apple]
- Do not reinterpret familiar meanings [Apple]: magnifying glass search, + add, … more, × close, ✓ done, trash can delete, pencil edit, three lines of decreasing length filter/sort.
- A symbol without text needs `aria-label`. Next to text it is `aria-hidden` or has no name of its own. If no symbol is unambiguous, use the word. [Apple]
- Mirror forward and back arrows in right-to-left languages, but not check marks and magnifying glasses. [Apple: mirror navigation; rest derived]

## 7. Navigation
### 7.1 Which one?

| Situation | Pattern |
|---|---|
| 2–5 areas of equal rank | tab bar, from 800 px the same areas in the sidebar |
| more areas or collections | sidebar with sections; on the phone the 3–4 most important tabs, the rest in their lists |
| subview | Back in the toolbar, the tab stays highlighted |
| views of the same data | segment in the content |
| website with few pages | toolbar with text links, on the phone a menu (recipe 16.3) |

### 7.2 Tab bar (`.ui-dock > .ui-tabbar`)
- Anatomy: glass capsule with tabs, next to it, **separate**, search as a circle. Optionally an accessory bar above.
- Dimensions [own decision]: 62 px tall, 16 px from the bottom edge (or safe area if larger), 8 px gap, at most 420 px wide.
- Tabs only navigate, never trigger actions and never disappear. Empty areas explain themselves. [Apple]
- One-word labels. [Apple] Guideline: at most 9 letters [own decision].
- Rest: gray surface beneath the accent color. Dragging: glass lens; symbols in it carry the accent color and bend only at the lens edge. **The view only changes on release.** [own decision]
- Tapping the active tab leads to its root; if you are already there, to the top. [derived, common iOS behavior]
- The accessory bar only shows what is running across all views, never “Checkout”. [Apple]

### 7.3 Sidebar (`.ui-sidebar > .lg.ui-panel`)
- Floats with a 12 px gap, content runs beneath it. [Apple: floating, inset; number E]
- Structure from the top: app name and hide button, search field (flat), main areas, sections with headings.
- At most two levels. [Apple] Nothing urgent at the very bottom. [Apple]
- Can be hidden, but is visible at first [Apple]: `--sidebar: 0px` on `<html>`, then the show button appears in the toolbar. Focus moves to the respective other button.
- Row 40 px, selection with `--lg-sel` and accent, `aria-current="page"`.

### 7.4 Toolbar (`.ui-toolbar`)
- Three zones: **leading** sidebar, Back · **center** title · **trailing** group, then, set apart, the tinted main action. [Apple]
- At most three groups. [Apple] Never symbols and text in the same glass body. [Apple]
- Related symbols share one glass (`.lg.ui-group`), each cell 48 × 44 px.
- Main action: a symbol on the phone, text on the desktop (“New find”), both with the same name for screen readers. [own decision]
- Back is a circle without a word. [Apple]

### 7.5 Title and scroll edge
- The Large Title is in the content and scrolls with it. As soon as it slides under the toolbar, the small title fades in (160 ms) and the soft edge appears. [Apple: behavior; implementation E]
- One rule controls both: the attribute `data-scrolled` on `<html>` when the bottom edge of the `h1` is above 62 px.
- The edge is a gradient of `--bg-1`: **opaque** behind the title (up to 56% of its 96 px), then fading out softly, without blur. Half-transparent edges leave buttons and photos as blurry blotches behind the title. [own decision]
- At most one edge per view, never as decoration. [Apple] So there is none at the bottom; the tab bar carries itself.
- Pinned table headers or dense bars: hard edge, i.e. opaque `--bg-1` with a 1 px `--separator`. Do not mix it with the soft one. [Apple]
- Titles under 15 characters, not the app name. [Apple]

### 7.6 Search
- One central search. [Apple] Phone: its own circle next to the tabs; tapping it replaces the tabs with the field and a close circle. Desktop: at the top of the sidebar.
- The placeholder names the scope (“Hikes and finds”). Results while typing, grouped by type, clear button in the field. [Apple]
- Before typing: suggest what can be searched for. With no results: repeat the term, offer a way out.
- The keyboard must not cover the field: `visualViewport` sets `--kb` (see example).

### 7.7 Address and history [derived]
Every view has an address. Back in the browser works. On returning, the scroll position is restored. `document.title` names the view. Swiping from the edge belongs to the browser.

## 8. Presentation
| Component | When | Not when |
|---|---|---|
| **Menu** | 3 or more actions, or a choice of 2–7 | only one action: use a button directly |
| **Action sheet** (menu with a sentence above) | decision about an action just triggered | warning without a trigger |
| **Popover** | little content related to the trigger, from 800 px | phone: use a sheet |
| **Sheet** | self-contained task, e.g. entering something | multi-step or long: its own view |
| **Alert** | unexpected, permanent loss or a blocker | success, information, anything that can be undone |
| **Message with Undo** | after deleting individual things | permanent operations |

**Always [Apple]:** only one modal window at a time; an obvious way out; the title names the task; ask before data is lost.

### 8.1 Sheet `dialog.ui-modal > form.lg.ui-sheet`
- Header: leading × (Cancel, gray), center title, trailing ✓ (Done, accent surface). Never Done without Cancel. [Apple] Both buttons are flat because they lie on glass.
- Phone: at the bottom, inset by 8 px, radius 38, grabber, dragging the header closes it from 110 px. Desktop: centered, at most 520 px wide, without a grabber. [Apple: principle; numbers E]
- The height follows the content, at most window − 24 px, then the body scrolls.
- Dim the background by 28% (dark 50%). If the rest stays usable, do not dim it and use `show()` instead of `showModal()`.
- Unsaved changes: ×, Escape, clicking outside and dragging away open the action sheet at the × button (“Discard changes”, “Keep editing”). Without changes it closes immediately.

### 8.2 Menu `data-lg-menu="id"` → `.lg.lg-menu`
- **The entire button becomes the menu.** Its symbol fades out, its glass grows, and one corner of the menu lies in its place. The button is never visible next to it or below it at the same time. [Apple: the menu lies over the trigger, anchored at its corner; motion E] Closing runs in reverse and the symbol returns.
- Corner depending on space: from the right half of the screen to the left, otherwise to the right; upward if there is no room below. In a glass group, the whole group transforms.
- The same everywhere: “…” in the toolbar, “…” in a list row (starts without glass), × in the sheet as an action sheet.
- Row 44 px (pointer 38), at least 220, at most 300 px wide. Groups with `<hr>`, destructive items last and red. [Apple: order; numbers E]
- Clear glass: shapes beneath stay recognizable, the edge refracts them (Design Language 1, chapter 7.2). Red light `#7c0012`, dark `#ffa6a8`.
- “…” only when something will still be asked. [Apple] Symbols: all or none within a group. [Apple]
- Choice of several: check mark in front, `role="menuitemradio"` and `aria-checked`.
- Keyboard, tapping outside, focus and `aria-expanded` are handled by `liquid-glass.js`. The app fills in the content in the `lg-menu` event, see `fill` in `example.html`.
- Context menus only as an addition; everything in them can also be reached through “…”. [Apple]

### 8.3 Alert `dialog.ui-modal[role=alertdialog] > .lg.ui-alert`
- 320 px, left-aligned text, strong title. [Apple: left-aligned and bolder in the new design; number E]
- The title asks something specific (“Delete all finds?”), the text states the consequence. Two buttons of equal size: Cancel leading, the verb trailing. At most three, then stacked with Cancel at the bottom. [Apple]
- No button is the default when something would be permanently lost: focus starts on the title (`h2 tabindex="-1"`), Return triggers nothing. Escape cancels. [Apple: Cancel is never the default, Return may be absent]

### 8.4 Technique
Glass in a `<dialog>` only materializes if the order is right: `showModal()` → wait two frames → remove `lg-off` → only now set focus (hidden glass does not accept it). Closing: set `lg-off` → 320 ms → `close()`. No `opacity` on the dialog or its ancestors, otherwise the glass no longer refracts anything. The script itself moves a menu opened from a sheet into the dialog. In the `cancel` event, check `LiquidGlass.menuOpen` first so that Escape only closes the menu. Ready-made functions: `openModal`, `closeModal`, `ask` in `example.html`, `LiquidGlass.openMenu` in the library.

## 9. Components
Dimensions are [own decision] unless noted. “Pointer” = `(pointer: fine)` from 800 px.

### 9.1 Buttons
| Kind | Class | Height | Surface | For |
|---|---|---|---|---|
| Main action on the glass layer | `.lg[data-lg=tint]` | 44 | tinted glass: background × accent | one per view |
| Glass button | `.lg` / `.lg.lg-icon` | 44 | glass regular | toolbar, floating |
| Filled | `.ui-btn.primary` | 44, pointer 36 | `--accent-fill` | main action in the content |
| Gray | `.ui-btn` | 44, pointer 36 | `--fill-1` | second choice |
| Text | `.ui-btn.plain`, `.ui-link` | 44 hit height | none | “All finds” |
| On photo | `.ui-btn.photo` | 44, pointer 36 | white | header image |
| Destructive | `.ui-btn.danger` | 46 | `--danger-fill` | only in the alert |
| Round | `.ui-btn.round` | 44 | depending on kind | × and ✓ in the sheet |

States for every button: rest · hover (only `@media (hover: hover)`) · pressed (**grows** everywhere: 1.08 on small to 1.04 on wide buttons, springy; glass additionally with light; never smaller) · focus (3 px ring) · disabled (45%, `disabled`) · busy (spinner instead of symbol, text “Saving…”, width stays). Importance through style, not size. [Apple] Spacing about 12 px around bordered and 24 px around borderless targets. [Apple]

### 9.2 Hit areas
Touch 44 × 44 px. [Apple: iOS default] Pointer at least 28 × 28 px. [Apple: macOS default] What is visible may be smaller, the area may not.

### 9.3 Switch, slider, segment, stepper
- **Switch** `.lg-switch`: only in list rows, takes effect immediately; while dragging, the track already changes color, the value counts on release. Label via `aria-labelledby`. [Apple: iOS rule] Additional outline (`--edge`) so that “off” also has 3:1 on white. [own decision]
- **Slider** `.lg-slider`: the value is shown as a number next to it, full row width below the label. At the far left the track is empty, at the far right full.
- **Segment** `.lg-tabs.lg-seg` (the same lens as the tab bar): 2–5 nouns of equal width, filters or changes the presentation, triggers nothing. [Apple] Full width on the phone, 340 px to the right of the title on the desktop.
- **Stepper** `.ui-stepper`: two cells of 48 × 36 each in a row of at least 44 px, value visible to the left. [Apple: value next to it]

### 9.4 Card `.ui-card`
The whole card is a link. Image 16:10 with an 8 px margin, below it a Headline and one line of Subhead. No shadow, no border: the jump in brightness `--bg-1` → `--bg-2` is enough. At most one extra piece of information, no button in the card. In the shelf (`.ui-shelf`), the next card visibly peeks in and shows that there is more. [Apple: hint at further scrolling]

### 9.5 Accessory bar and message `.ui-accessory`
52 px tall glass capsule above the tabs. Two lines of text, both in full ink (`--lg-ink`, measured ≥ 6.9:1), the first 600; one gray button. A message with “Undo” stays until you close it or undo: controls do not disappear after a time. [Apple] `role="status"`.

## 10. Lists and forms
- **Group** `.ui-list`: white surface, radius 24. Title above in sentence case (Subhead 600), never in ALL CAPS. [Apple] Note below as a Footnote.
- **Row** `.ui-row`: 52 px (pointer 44), padding 16. The separator starts at the text, not at the image (`--row-indent`), and is absent above the first row.
- Structure: thumbnail 48 · title + second line · value (gray, right) · accessory. One accessory per row: an arrow leads deeper, “…” opens actions, a switch switches. [Apple: meanings of arrow and info]
- Long names wrap; the row grows. Short dates: “Today”, “Dec 20”.
- A row's actions are behind “…”. Swiping may exist in addition, never as the only way. [Apple]
- On wide surfaces, show lists with more than three pieces of information as a table: header with nouns, numbers right-aligned, sortable.

**Form**
- Row = `label.ui-row.ui-field`: label on the left 6.5 rem, input on the right; if it gets tight, the input slides below. The label always stays visible. [Apple]
- Use native fields: `date`, `time`, `<select>`, `inputmode`, `autocomplete`. [derived]
- Prefill what you know (date = today). [Apple]
- Validate on leaving the field, not while typing. The error appears directly below the group, in words, with `aria-describedby`. Done is disabled until everything necessary is there. [Apple]
- On touch, do not focus the first field automatically: the keyboard would cover the sheet. With a pointer, do. [derived]

## 11. Motion
Apple gives no numbers. All values are [own decision], glass values from Design Language 1.

| Process | Duration | Curve | Token |
|---|---|---|---|
| Small title, color change in a button | 160 ms | ease | `--quick` |
| Press / release, glass and content: larger and back | 460 ms | spring | `--lg-move`, `--lg-spring` |
| Change view: fade in + 8 px up | 240 ms | ease-out | `--view` |
| Scroll edge | 240 ms | ease | `--view` |
| Button becomes menu / back | ≈ 400 / 300 ms | spring 230/25, 330/35 | in the script |
| Sheet up / down | 480 / 320 ms | `--lg-settle` / accelerating | same |
| Alert, glass appears from 0.9 | 320 ms | ease | `--lg-lift` |
| Lens follows the finger | ≈ 420 ms | spring 300/26 | in the script |

- Closing is faster than opening. What comes from below leaves downward. [Apple: second sentence]
- Never make people wait for an animation: input counts immediately. [Apple]
- Frequent things stay still. Switching tabs shows only the lens and the short fade-in. [Apple: principle]
- No motion for cards appearing on scroll, no parallax, no endless loops.
- `prefers-reduced-motion`: movement becomes a crossfade or is dropped, springs off, the sheet appears immediately. [Apple: principle]

## 12. Feedback, loading, emptiness
| Situation | Pattern |
|---|---|
| < 300 ms | show nothing [E] |
| A view is being built | placeholders in the real shape (`.ui-skeleton`), navigation usable immediately |
| Duration unknown | `.ui-spinner`, without “Loading”; screen readers get `role="status"` with text |
| Duration known | `<progress class="ui-progress">` and a number or remaining time |
| Action in a button | spinner in the button, text naming the process (“Saving…”) |
| Success | the result shows itself (new row in the list); no message |
| Deleted | row gone, message with “Undo” |
| Field error | below the field |
| View error | empty state with the cause and “Try again” |
| Nothing there | `.ui-empty`: symbol, what is missing, what you can do, one button |

Avoid switching from circle to bar; placeholders and content have the same dimensions. [Apple: the former; the latter E] Pull to refresh never replaces automatic refreshing. [Apple]

## 13. Texts
**Voice:** calm, precise, addressing people as “you”, without exclamation marks. [own decision] No “we” in errors, no “Oops”. [Apple] Sentence case throughout, also where Apple uses title case in English. [own decision]

| Place | Like this | Not like this |
|---|---|---|
| Button | Start hike | OK, Let's go! |
| Link | All hikes | Click here |
| Menu | Save as table | Export |
| Alert title | Delete all finds? | Warning! |
| Alert text | 5 finds will be permanently removed. Hikes will be kept. | Are you sure? |
| Alert buttons | Cancel · Delete | No · Yes |
| Field error | Enter a name to save the find. | Invalid input |
| View error | The map couldn't be loaded. Check your connection. | Oops, something went wrong |
| Empty | No finds yet. Record what you come across along the way. | No data |
| Search empty | No results for “xyz”. Check the spelling or try a shorter term. | 0 results |
| Switch | Remind me in the evening | Enable reminder feature |
| Note | The location of a find is stored on this device only. | We protect your privacy |
| Busy | Saving… | Please wait |
| Permission | Your location records where you found something. | Location is required |

- Most important first, one thought per sentence. Buttons: a verb, one or two words in the alert. [Apple]
- Format numbers for the page language: `toLocaleString('en')`, “4.2 km”, non-breaking space before units.
- The same thing has the same name everywhere: “find”, never also “entry”.

## 14. Accessibility
- **Contrast:** text 4.5:1, from 24 px or 18.66 px bold 3:1, outlines of controls 3:1. On glass, measure at the worst spot while scrolling, not in a still.
- **Keyboard:** everything reachable. Document order = sidebar, toolbar, content, bottom bar. Arrows in menus. Focus ring 3 px in `--accent`, 2–3 px offset, never remove it. A dialog holds focus and returns it.
- **Semantics:** `nav`, `main`, `header`, one `h1` per view, real `button`/`a`/`input`. `aria-current` in the navigation, `aria-expanded` on menu buttons, `role="switch"`.
- **Zoom:** never lock it. At 200% text size everything stays readable and reachable; bars do not grow along. [Apple: not everything has to grow equally]
- **Reduce transparency:** glass almost opaque, no refraction, the edge becomes a surface. Browsers without this query: the interface must keep its contrast values with normal glass too.
- **More contrast:** separate color values, outlines on groups, cards, buttons and glass.
- **Forced colors** (Windows): glass and groups get a border.
- **Images:** describe content, decoration `alt=""`. Charts with a name and key value.
- **Left ↔ right:** logical properties (`inline-start`), mirror sliders and arrows.

## 15. Do and don't
**Do**
- Start with the content; a view must be understandable without glass.
- Let colorful or structured content run under the bars so the glass has something to refract.
- Set one visual moment per app (header image, map) and keep the rest calm.
- Let edges line up: toolbar margin = page margin = card margin.
- Make every visible control work, even in a prototype.

**Don't**
- Glass cards, a full-width glass header, glass within glass.
- Gradients as decoration, glows, large shadows under cards.
- Two tinted buttons side by side; accent color for headings.
- Imitated window buttons, status bars, device frames, the Apple logo, SF files.
- Labels above sections such as “DISCOVER”; badges on everything; stat fields that answer no question.
- Alerts for success, messages that time out, confirmation for things that can be undone.

## 16. Three recipes
### 16.1 Media app (music, photos, podcasts)
```
Phone                                Desktop
┌ [Back]             [Group] [+]  ┐  ┌─────────┐ [Back]     Title    [Group] [New]
│  Header full bleed, Large Title │  │ Search  │ Header image runs beneath the bar
│  Section ▸ shelf with cards     │  │ Areas   │ Grid of 3–4 cards
│  Section ▸ list with thumbnails │  │ ─ Lists │ Table: title, length, date
│ ( Now playing       ▶  ⏭ )      │  │         │      ( Now playing   ▶ ⏭ )
└ ( Tab Tab Tab Tab )  ( Search ) ┘  └─────────┘
```
- Now playing: `.ui-accessory` with a 40 px image, title, two symbols. Tapping opens a tall sheet.
- Full-screen playback: image or film fills everything. There, use **only** Clear with `data-lg-dim`: three round buttons 84 / 120 / 84 px, Close at the top leading. Sliders lie flat on the dimming.
- Dark-only is allowed here. [Apple: immersive media] Take the accent from the brand, not from the cover, otherwise its meaning changes.
- Do not start with sound automatically. [Apple]

### 16.2 Settings
```
Settings                             Large Title, column max. 640 px
Recording                            .ui-list-title
┌ Remember location          (●) ┐   .ui-row + .lg-switch, takes effect immediately
└ Remind me in the evening   (○) ┘
The location stays on the device.    .ui-list-note: what happens when “on”
Maps
┌ Unit          Kilometers   ⌃⌄ ┐    native select
└ Storage             2.0 GB     ┘    slider below, full width
┌ Delete all data…               ┐    separate group, red text, then alert
```
- No “Save”: changes apply immediately. Frequent things at the top, permanent ones at the bottom in their own group.
- From about seven groups, split into subviews; on the desktop, list on the left, content on the right.
- No switch for light/dark. Task-related options (sorting) belong in the view, not here. [Apple]
- The accent only appears in controls and links; toolbar without a main action.

### 16.3 Landing page
```
[Name]        Features  Pricing  Help          [Download]  text glass centered, main action tinted and separate
┌ .ui-bleed, 80–100svh ──────────────────────────────┐
│ One sentence that states the benefit (title ≤ 64 px)│
│ One line about it. [Download]  Watch the film       │
└─────────────────────────────────────────────────────┘
Section: large image + 2 sentences, text max. 65ch       spacing 96–160 px
Section: three examples in use (no icon boxes)
Pricing as .ui-list · questions as <details> in .ui-list · footer as Footnote
```
- Glass exists only in the header, nowhere else. The only exception: the play button on a film (Clear, then hide the header).
- Heading: `font: 700 clamp(2.125rem, 6vw, 4rem)/1.08`. This is above Apple's text styles and applies only to marketing pages. [own decision]
- Phone: the header keeps name, menu circle and main action; no tab bar, because there are no app areas.
- The same main action at most three times on the page, always with the same word. Every screen has one thought.
- No scroll motion needed; if there is any, then one image that explains the process.

## 17. Contradictions resolved
| Contradiction | Decision | Reason |
|---|---|---|
| 44 pt “general rule” versus 28 pt “minimum” (Apple/Apple) | touch 44, pointer at least 28 | the respective default of each source; the minimum is not a goal |
| Contrast: Apple allows 3:1 from 18 pt and for everything bold, WCAG is stricter, the Dark Mode page wants 7:1 | WCAG as the floor; `--label-1` everywhere and `--label-2` in dark on `--bg-1`/`--bg-2` ≥ 7:1 | 17 px bold is not “large” in the browser |
| Action sheet: Cancel at the bottom (HIG) versus anchored to the trigger (new design) | anchored, with an explicit counter-choice as the last row; clicking outside counts as Cancel | newer source, shorter path |
| Alert after a deliberately chosen deletion: according to Apple without red style and confirmable with Return; Buttons page: never make destructive actions the primary button | red, no default button | there is only ever an alert here for permanent things; deliberate deviation |
| Menu symbols: “sparingly” versus new design with symbols | all in the group or none, only unambiguous ones | satisfies both |
| Never glass in the content layer, but switches and sliders become glass | only while being touched; also applies to the segment | named by Apple as an exception, segment according to WWDC |
| No glass on glass, but menus grow out of bars and sheets | the ban applies per surface; a new presentation may lie above | otherwise menus would be impossible |
| Only one modal at a time, but a confirmation is needed in the sheet | confirmation as an action sheet at the ×, no second dialog | stays in context |
| Body 17 (iOS) versus 13 (macOS) | 17 on the phone, 15 with a pointer from 800 px | browser windows are farther away than a phone, 13 is too small on the web |
| macOS: small controls are rounded rectangles, iOS: capsule | capsule everywhere | one language of form; dense professional tools may use radius 8 |
| iPad: tab bar at the top, Mac: sidebar | sidebar from 800 px | same function, fewer variants |
| Cursor: Apple arrow on buttons, web hand | hand | familiar in the browser; the material already sets it |
| With Apple, Tab only reaches content, on the web everything | everything focusable | WCAG, full keyboard access |
| Haptics | dropped; light in the glass and immediate state change | iOS Safari does not offer them reliably |
| Scroll edge: one per view, but bars at the top and bottom | top only | at the bottom the glass carries it; measured ≥ 4.5:1 |
| Transient hint (web habit) versus “hide nothing after a time” | the message stays until action is taken | Apple, plus screen readers and motor abilities |
| System blue (0 136 255): white on it only 3.5:1 | surface `#175fd6` | as tinted glass over white it is the pure color, so ≥ 5:1 |

## 18. Checklist
0–10 per item. **10** met with nothing to improve · **7** small deviation · **4** rule recognizable but broken · **0** missing. **Goal: average ≥ 8.5, none below 7.** Check at 390 × 844 and 1280 × 800, light and dark.

| # | Criterion | How to measure | 10 means |
|---|---|---|---|
| 1 | Layers | turn off the glass (`.lg::before{display:none}`): is the content still complete? Count glass in the content | 0 glass in the content, 0 glass on glass |
| 2 | Restraint | count visible glass bodies and tints | ≤ 6 bodies, ≤ 1 tint |
| 3 | Hierarchy | shrink the picture to 25% | title, main content, main action recognizable in this order |
| 4 | Alignment | draw vertical lines at the page margin | toolbar, title, cards, lists line up to 1 px |
| 5 | Radii | recalculate inner = outer − gap | all pairs from 3.4 are right |
| 6 | Type | read out sizes | only table styles, none < 11 px, one `h1` |
| 7 | Color | click everything accent-colored | all of it is operable or selected |
| 8 | Contrast | worst 2% of the pixels behind text, 5 scroll positions | ≥ 4.5:1 or 3:1 everywhere |
| 9 | Navigation | tab ↔ sidebar, Back, address, scroll position | everything equally reachable, Back is always right |
| 10 | Presentation | open sheet, menu and alert, close each with Escape and click | origin visible, focus returns, nothing gets lost |
| 11 | States | empty, no results, error, long text, disabled | all designed, nothing overlaps |
| 12 | Widths | 320, 390, 700, 800, 1280, 1920 | no horizontal scrolling, no gaps |
| 13 | Large text | `html{font-size:200%}` | nothing cut off, everything reachable |
| 14 | Keyboard | put the mouse away, complete the main task | works, order logical, ring always visible |
| 15 | Settings | motion, transparency, contrast, system change during use | each takes effect, nothing flashes or stays light |
| 16 | Motion | times per chapter 11, double-tap quickly | nothing waits, nothing jumps |
| 17 | Texts | read every button without its surroundings | verb and goal clear, no pattern from the “Not like this” column |
| 18 | Its own face | cover the name: which app is this? | one clear visual idea, not a component showcase |
| 19 | Cleanliness | console, network | no errors, nothing loaded from outside, no Apple trademarks |

For the glass itself, the checklist in Design Language 1, chapter 12, applies in addition.

## 19. Limits
- Full refraction exists in Chromium. Safari 26.4+ and Firefox refract buttons and plates over areas with `data-lg-mirror`, as well as open menus and the dragged lens, and fixed bars via `data-lg-mirror="page"`. The example app does not use `page` because of its soft scroll edge: bars, sidebar and sheets show blur, saturation and specular edge there, as does everything in older Safari. On fast swipes on iPhone and iPad, fixed bars briefly show the plain, clear glass; the refraction returns as soon as the page slows down. Overview in Design Language 1, chapter 11. The fixed bars were tested on an iPhone (iOS 27.2), the example app was not. The rules here do not depend on it.
- The tone of the glass comes from `data-lg-bg` or the system theme, not from the pixels beneath.
- With text-only enlargement (not page zoom), tab titles and glass button text stay in px.
- The behavior (dialog, history, search) is in the script of `example.html`, not in a library. In frameworks, adopt the sequences from chapters 7 and 8, call `LiquidGlass.init(element)` after inserting, and never remove a `.lg` as a direct child of a container, but together with its wrapper.
- The Apple rules this is based on are as of December 22, 2026. Apple changes values without notice.

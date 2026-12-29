# Liquid Glass

Two design languages for the web in the style of Apple's Liquid Glass.

| Folder | Contents | See it |
|---|---|---|
| `design-language-1-liquid-glass/` | The glass material only: specification, `liquid-glass.css`, `liquid-glass.js` | `test-website/index.html` |
| `design-language-2-liquid-glass-apple/` | Liquid Glass combined with Apple interface design | `example.html` in the same folder |
| `apple-design-rules/` | Summary of Apple's design rules, with sources | |

To run it locally, start `python3 -m http.server` in this folder and open the pages in your browser.

## Install

1. Download the repository (**Code → Download ZIP**) and copy `liquid-glass.css` and `liquid-glass.js` from `design-language-1-liquid-glass/` into your website's folder.
2. Load both files in the `<head>` of your page:

   ```html
   <link rel="stylesheet" href="liquid-glass.css">
   <script src="liquid-glass.js" defer></script>
   ```

3. Mark your content with `data-lg-mirror="page"` and place fixed bars next to it, not inside it. Every element with the class `lg` becomes glass:

   ```html
   <main data-lg-mirror="page"> … content … </main>

   <header style="position:fixed; top:16px; left:16px">
     <button class="lg">Hello glass</button>
   </header>
   ```

All components and attributes are described in chapter 11 of [`DESIGN-LANGUAGE.md`](design-language-1-liquid-glass/DESIGN-LANGUAGE.md#11-implementation).

## Upgrade from v1 to v2

New in v2: glass in fixed bars also refracts in Safari 26.4 and later (including iPhone and iPad), and refraction now works in Firefox. In Chrome and Edge, scrolling is smoother. Class names and attributes from v1 keep working.

1. Replace `liquid-glass.css` and `liquid-glass.js` with the new files.
2. Put `data-lg-mirror="page"` on the element that wraps your content. If it already carries `data-lg-mirror`, add the value `page`:

   ```html
   <main data-lg-mirror>          <!-- v1 -->
   <main data-lg-mirror="page">   <!-- v2 -->
   ```

3. Check that fixed bars lie outside this element. If your page blurs or fades the content beneath the bar, keep `data-lg-mirror` without `page`.
4. Reload the page without the cache (Ctrl+Shift+R, on a Mac Cmd+Shift+R). If visitors may still have the old files cached, change the address, for example `liquid-glass.js?v=2`.

## Browsers

| Browser | Refraction |
|---|---|
| Chrome, Edge | yes, everywhere |
| Safari 26.4 and later, all browsers on iPhone and iPad from then on, Firefox | yes, above content with `data-lg-mirror`; in fixed bars with `data-lg-mirror="page"` |
| Older Safari | no, a simpler look with blur and highlights |

## Files

`liquid-glass.css` and `liquid-glass.js` exist three times and must stay identical. The source is `design-language-1-liquid-glass/`.

The folders `references/` and `comparison/` mentioned in the texts are left out on purpose: the rights to the reference images belong to their creators. For the photos that are included, see the `IMAGE-CREDITS.md` files.

## License

Code and texts are released under the MIT License, see [LICENSE](LICENSE). The photos keep their own license, see the `IMAGE-CREDITS.md` files.

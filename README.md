# Liquid Glass

Two design languages for the web in the style of Apple's Liquid Glass.

| Folder | Contents | See it |
|---|---|---|
| `design-language-1-liquid-glass/` | The glass material only: specification, `liquid-glass.css`, `liquid-glass.js` | `test-website/index.html` |
| `design-language-2-liquid-glass-apple/` | Liquid Glass combined with Apple interface design | `example.html` in the same folder |
| `apple-design-rules/` | Summary of Apple's design rules, with sources | |

To run it locally, start `python3 -m http.server` in this folder and open the pages in your browser.

Refraction works out of the box in Chrome and Edge. In Safari 26.4 and later (including iPhone and iPad) and in Firefox it works when the content carries `data-lg-mirror="page"`:

```html
<main data-lg-mirror="page"> … content … </main>
<header style="position:fixed"><nav class="lg"> … </nav></header>
```

Older versions of Safari show a simpler look without refraction.

`liquid-glass.css` and `liquid-glass.js` exist three times and must stay identical. The source is `design-language-1-liquid-glass/`.

The folders `references/` and `comparison/` mentioned in the texts are left out on purpose: the rights to the reference images belong to their creators. For the photos that are included, see the `IMAGE-CREDITS.md` files.

## License

Code and texts are released under the MIT License, see [LICENSE](LICENSE). The photos keep their own license, see the `IMAGE-CREDITS.md` files.

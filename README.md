# Liquid Glass

Zwei Design Languages für das Web im Stil von Apples Liquid Glass.

| Ordner | Inhalt | Zum Ansehen |
|---|---|---|
| `design-language-1-liquid-glass/` | Nur das Glasmaterial: Beschreibung, `liquid-glass.css`, `liquid-glass.js` | `test-website/index.html` |
| `design-language-2-liquid-glass-apple/` | Liquid Glass mit Apple Interface Design | `beispiel.html` im selben Ordner |
| `apple-design-regeln/` | Zusammenfassung von Apples Designregeln mit Quellen | |

Lokal starten: `python3 -m http.server` in diesem Ordner, dann die Seiten im Browser öffnen.

Die Lichtbrechung läuft in Chrome und Edge ohne Zutun. In Safari ab 26.4 (auch iPhone und iPad) und in Firefox läuft sie, wenn der Inhalt `data-lg-mirror="page"` trägt:

```html
<main data-lg-mirror="page"> … Inhalt … </main>
<header style="position:fixed"><nav class="lg"> … </nav></header>
```

Älteres Safari zeigt eine einfachere Darstellung ohne Brechung.

`liquid-glass.css` und `liquid-glass.js` liegen dreimal vor und sollen gleich bleiben. Die Quelle ist `design-language-1-liquid-glass/`.

Die in den Texten erwähnten Ordner `referenzen/` und `vergleich/` fehlen hier mit Absicht: Die Rechte an den Referenzbildern liegen bei ihren Urhebern. Zu den eingebundenen Fotos siehe `BILDNACHWEIS.md`.

## Lizenz

Code und Texte stehen unter der MIT-Lizenz, siehe [LICENSE](LICENSE). Die Fotos behalten ihre eigene Lizenz, siehe die `BILDNACHWEIS.md`-Dateien.

# My True Colors / Mijn Ware Kleuren

A site for finding the exact shade and official name of your favorite color. You first pick one of sixteen color families, then each time the shade closest to your color, until one named color remains. Two rounds of nuance and a bounded color wheel tune that color further. At the end every common notation is ready to copy: HEX, RGB, HSL, HSB, CMYK, CIELAB, OKLCH, Tailwind and a CSS variable.

You can save a color to your palette. Saved colors appear on the home screen, where you build a palette of several colors, copy it as CSS variables or share it as a link (`#palette-…`). The palette is stored in your browser (localStorage), so the share link is also the way to move it to another device.

The site opens in English and has a Dutch version (EN/NL switch at the top; the choice is remembered in the browser). The color names themselves are the official English names from the Color Name List in both languages.

## Structure

- `index.html`: the whole site (HTML, CSS and JavaScript in one file, no build step).
- `colors.json`: 31,993 color names with their HEX code and whether the name is common.
- Distances between colors are measured in OKLab.

To view it locally, use any static server, for example `python3 -m http.server`, since the site fetches `colors.json`.

## Source of the color names

`colors.json` is derived from the [Color Name List](https://github.com/meodai/color-names) by David Aerne and contributors, released under the MIT license (see `LICENSE-color-names.txt`). Pantone names are not included, since that library is owned by Pantone.

---

## Nederlands

Een site om de exacte tint en naam van je lievelingskleur te vinden. Je kiest eerst een van zestien kleurfamilies en daarna telkens de tint die het dichtst bij je kleur ligt, tot er één benoemde kleur overblijft. Twee rondes nuance en een begrensd kleurenwiel stellen die kleur verder af. Op het einde staan alle gangbare notaties klaar om te kopiëren, en kun je de kleur bewaren. Bewaarde kleuren komen op het beginscherm te staan, waar je een palet van meerdere kleuren opbouwt, kopieert als CSS of deelt via een link. Het palet staat in je browser opgeslagen; via de link neem je het mee naar een ander toestel.

De site opent in het Engels; bovenaan schakel je naar het Nederlands. De kleurnamen blijven in beide talen de officiële Engelstalige namen uit de Color Name List.

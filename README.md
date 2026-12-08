# Mijn Ware Kleur

Een site om de exacte tint en naam van je lievelingskleur te vinden. Je kiest eerst een van zestien kleurfamilies en daarna telkens de tint die het dichtst bij je kleur ligt, tot er één benoemde kleur overblijft. Twee rondes nuance en een begrensd kleurenwiel stellen die kleur verder af. Op het einde staan alle gangbare notaties klaar om te kopiëren: HEX, RGB, HSL, HSB, CMYK, CIELAB, OKLCH, Tailwind en een CSS-variabele.

## Opbouw

- `index.html`: de volledige site (HTML, CSS en JavaScript in één bestand, zonder bouwstap).
- `colors.json`: 31.993 kleurnamen met hun HEX-code en of de naam gangbaar is.
- Afstanden tussen kleuren worden gemeten in OKLab.

Lokaal bekijken kan met eender welke statische server, bijvoorbeeld `python3 -m http.server`, omdat de site `colors.json` ophaalt.

## Bron van de kleurnamen

`colors.json` is afgeleid van de [Color Name List](https://github.com/meodai/color-names) van David Aerne en bijdragers, uitgegeven onder de MIT-licentie (zie `LICENSE-color-names.txt`). Pantone-namen zijn niet opgenomen, aangezien die bibliotheek eigendom is van Pantone.

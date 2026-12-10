# Frontend-Examen

Mijn examen van Frontend. De site staat live op:
https://jochemjolo.github.io/
Ik heb dit gedaan, omdat die anders problemen heeft met het vinden van robots.txt binnen in Frontend-examen zelf.
Op de repository jochemjolo.github.io staan precies de zelfde files

## Lokaal draaien

Open `index.html` in de browser, of start een lokale server:

```bash
python -m http.server 8000
```

De styles staan in `css/style.css` (bron: `css/style.sass`), de instellingen in `js/config.js`.

## Responsive

Getest op 320, 375, 768, 1024 en 1440 px breed. De screenshots staan in
`Test Results/na-fix/`.

Wat is aangepast:

- Productgrid: van 6 vaste kolommen naar `auto-fit` (2 kolommen op mobiel,
  3 op tablet, 5 op desktop). Geen horizontale overflow meer.
- Productkaarten zijn nu knoppen: met muis én toetsenbord te openen, met
  donkere tekst op lichtgrijs (contrast was 1,49:1).
- Contactformulier: echte `input`-velden, labels, validatie en het past
  binnen het scherm.
- Home heeft een echte `h1`/`h2`-structuur.

## SEO

- `robots.txt` met de juiste sitemap-URL.
- `sitemap.xml` met de echte URL en een `lastmod`.
- Paginatitel: "Robotica | Robots en robotica-kits kopen".
- `lang="nl"`, `<meta name="robots">`, canonieke URL, `<h1>` en `<main>`.
- Meta description in het Nederlands.

Resultaten:

- Lighthouse lokaal na de fixes: **Accessibility 100, Best Practices 100, SEO 100**
  (performance is hier niet gemeten).
- PageSpeed Insights mobiel: **Performance 100, Accessibility 100,
  Best Practices 96, SEO 100**. Screenshot:
  `Test Results/pagespeed/Pagespeed test Mobiel.png`.
- PageSpeed Insights desktop: **Performance 100, Accessibility 100,
  Best Practices 100, SEO 100**. Screenshot:
  `Test Results/pagespeed/Pagespeed test Desktop.png`.
- Google Search Console sitemap/indexering: **TODO invullen** (sitemap-URL:
  `https://jochemjolo.github.io/sitemap.xml`).

De live site draait op `https://jochemjolo.github.io/` (de repo
`JochemJolo.github.io`). Daarom verwijst de canonieke URL en de sitemap naar
die root-URL; `robots.txt` moet op de host-root staan.
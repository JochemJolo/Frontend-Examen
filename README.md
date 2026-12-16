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

Ik heb de site technisch geoptimaliseerd en daarna gecontroleerd met
**PageSpeed Insights** (performance/laboratoriumdata) en **Google Search
Console** (indexering). Hieronder staan de resultaten, wat ik heb aangepast en
wat ik als volgende stap aanraad.

### Wat er technisch is geregeld

- `robots.txt` op de host-root met `Allow: /` en de verwijzing naar
  `https://jochemjolo.github.io/sitemap.xml`.
- `sitemap.xml` met de echte URL en een `lastmod`.
- Unieke, beschrijvende paginatitel: "Robotica | Robots en robotica-kits kopen".
- Nederlandse `meta description` met de belangrijkste zoektermen
  (robots, robotica-kits, Edison Robot, Leo Rover, zonne-energie).
- `lang="nl"`, canonieke URL, `<meta name="robots" content="index, follow">`,
  één `<h1>`, een `<main>` en een logische `h1`/`h2`-structuur.
- `alt`-teksten bij alle afbeeldingen en een vaste `width`/`height` op het logo.
- Favicon en een `google-site-verification`-meta voor Search Console.
- Vaste, donkere tekst op een lichte achtergrond (contrast was 1,49:1), wat
  naast accessibility ook helpt bij leesbaarheid in zoekresultaten.

### PageSpeed Insights

Getest op `https://jochemjolo.github.io/`, mobiel en desktop, op 10-12-2026
via [pagespeed.web.dev](https://pagespeed.web.dev/).

| Categorie | Mobiel | Desktop |
| --- | --- | --- |
| Performance | 100 | 100 |
| Accessibility | 100 | 100 |
| Best Practices | 96 | 100 |
| SEO | 100 | 100 |
| Agentic Browsing | 2/2 | 2/2 |

- Screenshots: `Test Results/pagespeed/Pagespeed test Mobiel.png` en
  `Test Results/pagespeed/Pagespeed test Desktop.png`.
- Toelichting: `Test Results/pagespeed/info.md`.
- Mobiel staat Best Practices op 96 in plaats van 100; performance,
  accessibility en SEO zijn op beide apparaten 100.
- Onder "Discover what your real users are experiencing" staat **No Data**:
  er is nog te weinig verkeer voor velddata (CrUX), dus de scores komen uit
  laboratoriumdata. Dat is geen fout, maar betekent wel dat echte
  Core Web Vitals nog niet gemeten kunnen worden.
- Lighthouse lokaal na de fixes: **Accessibility 100, Best Practices 100,
  SEO 100** (performance daar niet gemeten).

### Google Search Console

- Property: URL-prefix `https://jochemjolo.github.io/`.
- Eigendom bevestigd met de `<meta name="google-site-verification">` in de
  `<head>` van `index.html`.
- Sitemap ingediend: `https://jochemjolo.github.io/sitemap.xml`.
- `robots.txt` staat op de host-root en blokkeert niets (`Allow: /`), dus de
  crawler mag alle pagina's ophalen.
- Gevonden probleem en opgelost: in `index.html` stond tijdelijk
  `<meta name="robots" content="noindex, nofollow">` (commit "Testing change").
  Daarmee sluit Google de pagina juist uit, ook al zegt Lighthouse SEO 100.
  De tag staat nu op `index, follow`, gelijk aan de live site.

Status in Search Console (aanvullen met de cijfers uit het account):

| Onderdeel | Waarde |
| --- | --- |
| Status sitemap | [invullen: bv. "Gelukt" + datum laatste download] |
| Ontdekte URL's via sitemap | [invullen] |
| Geïndexeerde pagina's (Pagina's → Indexering) | [invullen] |
| Pagina's met uitsluiting + reden | [invullen: bv. "Alternatieve pagina met canoniek label"] |
| Impressies / kliks / gemiddelde positie (Presteren) | [invullen: periode meenemen] |
| Screenshot | `Test Results/search-console/` (nog toevoegen) |

### Advies voor de vindbaarheid

1. **Eén URL voor drie "pagina's" is de grootste beperking.** Home, Products en
   Contact wisselen via JavaScript en delen dezelfde URL, dus Google ziet maar
   één pagina. Splits ze in echte URL's (`/producten/`, `/contact/`) of maak
   per product een eigen pagina met eigen titel en description.
2. **Interne links zijn nu `href="#"` met een `onclick`.** Een crawler volgt
   geen JavaScript-links. Gebruik echte `href`-waarden (of hash-links zoals
   `#producten`) zodat de navigatie crawlbaar en deelbaar wordt.
3. **Producten worden pas met JavaScript in de DOM gezet.** Google kan dat
   renderen, maar het is fragiel. Zet de producten in de HTML of voeg
   `Product`/`ItemList`-structured data (JSON-LD) toe, zodat naam, prijs en
   beschikbaarheid in de zoekresultaten kunnen verschijnen.
4. **Zoek op intentie, niet alleen op merk.** De producten heten nu vooral naar
   het merk (Edison, Leo Rover). Voeg categorie- en long-tail-teksten toe, zoals
   "robotica-kit voor kinderen" of "zonne-energie bouwpakket", waarop mensen
   daadwerkelijk zoeken.
5. **Blijf meten.** Performance is met 100 geen knelpunt, maar er is nog geen
   velddata. Houd in Search Console de sitemapstatus en het aantal
   geïndexeerde pagina's in de gaten en bekijk na verloop van tijd de
   Core Web Vitals.
6. **Overweeg een eigen domein.** `jochemjolo.github.io` is een subdomein van
   GitHub; een eigen domein werkt beter voor merkvertrouwen en backlinks.

De live site draait op `https://jochemjolo.github.io/` (de repo
`JochemJolo.github.io`). Daarom verwijst de canonieke URL en de sitemap naar
die root-URL; `robots.txt` moet op de host-root staan.
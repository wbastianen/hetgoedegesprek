# Het Goede Gesprek — Website

Een statische marketing-website voor Het Goede Gesprek, gebouwd met HTML en CSS. Geen build-stap nodig — gewoon de bestanden hosten.

## Projectstructuur

```
hgg-site/
├── index.html              Homepage
├── hoe-het-werkt.html      Product-detailpagina
├── voor-wijkteams.html     Persona-pagina voor wijkteams
├── demo.html               Demo-aanvraagformulier
├── css/
│   └── styles.css          Alle styling
├── images/
│   ├── hero.jpg            Hero-foto homepage
│   ├── wijkprofessional.jpg
│   ├── collaboration.jpg
│   ├── capture.jpg
│   ├── sharing.jpg
│   ├── practice.jpg
│   ├── avatar1.jpg ... avatar4.jpg
│   └── report.jpg
└── js/                     (leeg, voor toekomstig gebruik)
```

## Kleurpalet — "Warm Sociaal"

- **Diepgroen** `#1F4D3F` — vertrouwen en rust (primaire merkkleur)
- **Terracotta** `#D97757` — menselijkheid en energie (CTA's en accenten)
- **Ivoor** `#FAF7F2` — warme achtergrond
- **Donkergrijs** `#1A1F1C` — tekst, zachter dan zuiver zwart
- **Zachtgroen** `#E8F0EC` — highlights en badges

Alle kleuren zijn als CSS-variabelen gedefinieerd in `:root` van `styles.css`. Aanpassen op één plek werkt door op de hele site.

## Typografie

Plus Jakarta Sans (Google Fonts) — een warme humanist sans-serif die professioneel maar niet corporate aanvoelt.

## Afbeeldingen

Alle afbeeldingen zijn lokaal opgeslagen (Unsplash, royalty-free). Bij deployment zijn ze direct beschikbaar zonder externe afhankelijkheden.

## Demo-formulier

Het formulier op `demo.html` opent een mailto-link met alle ingevulde gegevens. **Belangrijk:** vervang in `demo.html` regel 235 het e-mailadres `hello@stijlbreuk.nl` door het juiste adres voor demo-aanvragen.

```javascript
window.location.href = 'mailto:hello@stijlbreuk.nl?subject=...'
```

## Deployment

Geen build-stap nodig. Upload de bestanden naar je hosting (Netlify, Vercel, Cloudflare Pages, of klassieke webhost). Zorg dat:

- `index.html` als startpunt wordt geserveerd
- De `images/` en `css/` mappen toegankelijk zijn
- HTTPS is ingeschakeld (vereist voor Google Fonts)

### Voorbeeld: Netlify
```bash
# Drag & drop de hgg-site folder op netlify.com/drop
# Of via CLI:
netlify deploy --prod --dir=.
```

### Voorbeeld: Vercel
```bash
vercel --prod
```

## Aanpassingen

### Tekst aanpassen
Open de relevante `.html` file. De HTML is geschreven met semantische namen (geen Tailwind-soup) zodat content gemakkelijk te vinden is.

### Kleuren aanpassen
In `css/styles.css`, regel 8-25 (`:root` block).

### Nieuwe pagina toevoegen
1. Kopieer `voor-wijkteams.html` als template
2. Pas de title, navigation `active` class, en content aan
3. Voeg de link toe in alle nav-blokken en footer

### Nieuwe afbeelding
Plaats in `images/` en verwijs ernaar als `images/jouw-foto.jpg`.

## Browser support

Modern browsers (Chrome, Safari, Firefox, Edge — laatste 2 versies). Geen IE11.

Gebruikte features:
- CSS Grid en Flexbox
- CSS custom properties (variabelen)
- `aspect-ratio` (voor afbeeldingen)
- `backdrop-filter` (voor sticky nav)

## Performance

- Geen JavaScript frameworks — alleen vanilla JS voor het demo-formulier
- Geen externe scripts (alleen Google Fonts CSS)
- Lokale afbeeldingen
- Inline SVG iconen (geen icon-library nodig)

Lighthouse score zou ~95+ moeten zijn op alle metrics.

## Licentie & credits

- Code: van jou (Stijlbreuk B.V.)
- Foto's: Unsplash (royalty-free, geen attributie verplicht maar wel netjes)
- Font: Plus Jakarta Sans (SIL Open Font License)

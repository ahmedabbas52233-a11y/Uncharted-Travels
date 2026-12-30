# Uncharted Travels: Pakistan heritage and land travel

A travel guide and tour booking site for heritage trips across Pakistan's five regions: Punjab, Sindh, Khyber Pakhtunkhwa, Balochistan and Gilgit-Baltistan. It covers UNESCO sites, Mughal buildings, Buddhist monasteries, Sufi shrines and overland routes.

**Live:** https://uncharted-travels.vercel.app

It is a static site in plain HTML, CSS and JavaScript: 8 pages, a shared stylesheet plus one per page, and one JS file. There is no framework and no build step. The only outside files are Google Fonts and Font Awesome.

## Pages

| Page | What's on it |
|------|--------------|
| `index.html` | Hero, the five regions, featured sites, a historical timeline, testimonials, newsletter signup |
| `about.html` | Company story, team, milestones, values |
| `destinations.html` | 30+ destinations, grouped by province |
| `historical-sites.html` | Taxila, Lahore Fort, Takht-i-Bahi and Mohenjo-daro in detail, plus a table of UNESCO sites |
| `cultural-insights.html` | Gandhara art, Mughal architecture, Sufism, Kalash culture, festivals, food and languages |
| `travel-guide.html` | Visas, safety by region, transport, budgets, packing and sample itineraries |
| `contact.html` | Booking form, FAQ, emergency contacts, office hours |
| `404.html` | Not-found page |

## Project structure

```
├── *.html             the 8 pages above
├── css/
│   ├── shared.css     colours, reset, nav, footer, utilities
│   └── <page>.css     one file per page
├── js/main.js         nav, scroll reveal, forms, FAQ, sliders
├── htmlpictures/      images, icons and link-preview images
├── manifest.json      web app manifest and icons
├── robots.txt
├── sitemap.xml
└── .hintrc            webhint settings
```

## Run it locally

```bash
git clone https://github.com/ahmedabbas52233-a11y/Uncharted-Travels.git
cd Uncharted-Travels
python3 -m http.server 8000
```

Then open http://localhost:8000. Opening `index.html` straight from the folder also works, because every path is relative.

## Design

- Dark background with copper and gold accents. The colours are CSS custom properties in `css/shared.css`. The muted grey text (`--mist`) has a contrast ratio of at least 5.2:1 on every background, above the WCAG AA minimum of 4.5:1.
- Cormorant Garamond for headings and Outfit for body text.

## Accessibility

- Skip link on every page, one `<h1>` per page, no skipped heading levels
- `<nav>`, `<main>` and `<footer>` landmarks
- The mobile menu sets `aria-expanded` and `aria-controls`
- Decorative icons are hidden from screen readers
- Anchor targets have `scroll-margin-top`, so the fixed nav doesn't cover them
- `prefers-reduced-motion` turns off the scroll animations and the homepage ticker

## JavaScript (`js/main.js`)

- Mobile menu below 1100px wide. The desktop nav needs that width for the logo, 7 links and the button.
- On the homepage the nav is transparent over the hero and darkens after 60px of scrolling.
- Sections fade in with `IntersectionObserver`.
- A back-to-top button appears after 400px.
- FAQ accordion, tour type picker and group size slider on the contact page.
- The booking and newsletter forms check required fields, then send a `fetch()` POST to the form's `action` URL. If that fails, they show a demo success message.

## Forms

The forms point at a placeholder Formspree address (`https://formspree.io/f/YOUR_FORM_ID`), so right now every submission ends in the demo message and nothing is sent. To make them work, create a free form on [Formspree](https://formspree.io) and put its URL in the `action` of the forms in `contact.html` and `index.html`. No other code needs to change.

## SEO and link previews

Each page has its own title and description, a canonical URL, Open Graph and Twitter Card tags with a preview image, and a theme colour. `sitemap.xml` and `robots.txt` use the live domain. If you deploy somewhere else, replace `https://uncharted-travels.vercel.app` in the HTML files, `sitemap.xml` and `robots.txt`.

## Performance

- Images below the fold use `loading="lazy"` and `decoding="async"`.
- Large photos are resized to the size they are shown at.
- Both Google Fonts domains get a `preconnect`, and Font Awesome loads with an SRI hash.

## Deployment

Any static host works. On Vercel, run `npx vercel` in the folder. On GitHub Pages, choose the `main` branch and `/ (root)` under Settings, then Pages.

## Contributing

Issues and pull requests are welcome. Fork the repo, make a branch from `main`, check your change at desktop and mobile widths, and open a pull request that says what you changed and why.

## License

MIT, see [LICENSE](LICENSE).

## Author

**Ahmad Abbas Hussain** · [GitHub](https://github.com/ahmedabbas52233-a11y) · [LinkedIn](https://www.linkedin.com/in/ahmadabbashussain)

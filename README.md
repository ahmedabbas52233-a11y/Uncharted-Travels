# Uncharted Travels: Pakistan Heritage & Land Travel

> Pakistan's definitive heritage travel guide. Explore 5,000 years of history across five regions: Punjab, Sindh, KPK, Balochistan, and Gilgit-Baltistan.

**Live demo:**[Deployment](https://uncharted-travels.vercel.app/)

---

## 📋 Overview

**Uncharted Travels** is a static multi-page website built with plain HTML, CSS, and vanilla JavaScript: no framework, no build step, no npm install. It's a heritage travel guide and booking portal for curated cultural and historical tours across Pakistan, covering UNESCO World Heritage Sites, ancient civilisations, Mughal architecture, Buddhist monasteries, Sufi shrines, and curated land routes.

8 pages, 9 stylesheets, one shared JS file, zero dependencies beyond two CDN links (Google Fonts, Font Awesome).

---

## 🗂️ Project Structure

```
Uncharted-Travels-main/
│
├── index.html                  # Home: hero, regions, featured sites, timeline, testimonials
├── about.html                  # Company story, team, milestones, mission
├── destinations.html           # Full destination listing by province (30+ locations)
├── historical-sites.html       # Deep-dive into major archaeological sites + UNESCO table
├── cultural-insights.html      # Culture, festivals, Gandhara art, Sufism, food, language
├── travel-guide.html           # Visas, safety, transport, budget, packing, itineraries
├── contact.html                # Multi-step booking form, FAQ, emergency contact
├── 404.html                    # Custom not-found page, matches site design system
│
├── css/
│   ├── shared.css              # Design tokens, reset, nav, footer, utilities, a11y
│   ├── index.css                 about.css                 contact.css
│   ├── destinations.css          historical-sites.css       cultural-insights.css
│   ├── travel-guide.css        # ...one file per page for its unique sections
│   └── 404.css                 # 404 page layout
│
├── js/
│   └── main.js                 # Nav, hamburger, scroll reveal, forms, FAQ, sliders
│
├── htmlpictures/                # ~75 image assets (photos, icons, OG previews)
│
├── manifest.json                # PWA manifest: name, icons, theme colour
├── robots.txt                   # Crawler rules + sitemap pointer
├── sitemap.xml                  # Search-engine sitemap (needs your real domain: see below)
├── .hintrc                      # webhint/Edge Tools linter config
├── LICENSE                      # MIT
└── README.md
```

No build tools, no frameworks, no npm. Drop the folder on any static host and it works exactly as-is.

---

## 🎨 Design System

### Colour Tokens
| Token | Hex | Usage |
|-------|-----|-------|
| `--void` | `#07070D` | Page background |
| `--stone` | `#12121A` | Card backgrounds |
| `--deep` | `#1C1C28` | Section backgrounds |
| `--slate` | `#252535` | Elevated surfaces |
| `--copper` | `#BF7A35` | Primary accent, CTAs |
| `--gold` | `#D4A843` | Highlight, numbers, active states |
| `--rust` | `#A03820` | Emergency/alert sections |
| `--parchment` | `#EBD9B8` | Body text |
| `--cream` | `#F7F0E0` | Headings |
| `--sand` | `#C8B08A` | Secondary text |
| `--mist` | `#9696AF` | Subdued text (WCAG AA compliant) |
| `--white` | `#FAFAF5` | High-contrast text |
| `--nav-h` | `68px` | Fixed nav height: used in `calc()` throughout for hero padding, scroll offsets, mobile menu positioning |

### Typography
- **Cormorant Garamond**: all headings, serif display type
- **Outfit**: body text, UI labels, nav

### External Dependencies
- [Google Fonts](https://fonts.google.com), Cormorant Garamond, Outfit
- [Font Awesome 6.7.2](https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.7.2/css/all.min.css), icons, loaded with an SRI integrity hash

That's the entire dependency list. No build tools, no frameworks, no npm.

---

## ♿ Accessibility (WCAG 2.1 AA)

Built to meet **WCAG 2.1 Level AA** across all pages.

### Contrast ratios (key pairs)
| Element | Background | Ratio | Status |
|---------|-----------|-------|--------|
| `--mist` text | `--void` | 6.96:1 | ✅ AA |
| `--mist` text | `--stone` | 6.46:1 | ✅ AA |
| `--mist` text | `--deep` | 5.84:1 | ✅ AA |
| `--sand` text | `--void` | 9.60:1 | ✅ AA |
| `--copper` | `--void` | 5.79:1 | ✅ AA |
| `--cream` headings | `--void` | 17.69:1 | ✅ AA |
| Newsletter placeholder | Input background | 7.19:1 | ✅ AA |
| Emergency subtext | Dark red bg | 8.50:1 | ✅ AA |

### Structural accessibility
- Skip-to-content link on every page, visible on focus
- Single `<h1>` per page, no skipped heading levels
- `<nav>`, `<main>`, `<footer>` landmarks throughout: every page's `<main>` correctly wraps its full content, including the hero
- Hamburger menu: full `aria-expanded` / `aria-controls` / `aria-label` state management, toggled in JS
- All decorative icons `aria-hidden="true"`; all functional icons have accessible labels
- Every `#anchor` target (region tabs, deep-dive sections, table-of-contents links) has `scroll-margin-top` set, so the fixed nav never covers content you jump to
- `@media (prefers-reduced-motion: reduce)` disables scroll-reveal animation, the homepage ticker, and other transitions for users who've asked their OS for reduced motion

---

## ⚙️ JavaScript Features (`js/main.js`)

| Feature | Description |
|---------|-------------|
| Hamburger menu | Toggles `.open` on `.nav-links`, swaps bars ↔ times icon, closes on outside click. Switches on below **1100px** (not 768px): the full desktop nav genuinely needs that much width for the logo, 7 links, and CTA button to fit without overlapping |
| Nav scroll darkening | On the homepage only, nav starts transparent over the hero and darkens after 60px of scroll |
| Scroll reveal | `IntersectionObserver` adds `.visible` to `.reveal` elements as they enter the viewport, staggered slightly per element |
| Scroll-to-top button | Appears after 400px of scroll, smooth-scrolls to top on click |
| FAQ accordion | Single-open accordion on the Contact page |
| Tour type selector | Click-to-select cards on the Contact page's tour picker |
| Booking form | Live progress indicator as fields fill in; validates with `reportValidity()` before showing success (so an empty form can't submit); attempts a real `fetch()` POST to its configured endpoint, falling back to a demo success state if that endpoint isn't set up yet: see [Making the Forms Real](#-making-the-forms-real) |
| Newsletter form | Same validate-then-submit-with-fallback pattern as the booking form |
| Region tabs / filter buttons | Simple active-state toggles on Destinations and Historical Sites |
| Group size slider | Live numeric display synced to the range input on the booking form |

**Note on "active" nav state:** which link shows as current-page is set directly in each page's HTML (`class="active"` on the matching `<a>`), not detected automatically via `window.location.pathname`. If you add more pages, remember to set this by hand.

---

## 🔍 SEO & Social Sharing

Every page has:
- Unique `<title>` and meta description (within recommended length ranges)
- `<link rel="canonical">`
- `<meta name="robots" content="index, follow">` (404.html correctly uses `noindex, follow` instead)
- Full Open Graph + Twitter Card tags, each pointing at a real, page-specific preview image already in `htmlpictures/`
- `manifest.json` linked, with a full icon set (16px, 32px, 180px apple-touch, 192px, 512px) generated from the actual logo: not stretched up from the small favicon
- `theme-color` set to the site's copper accent, so mobile browser chrome matches the brand

**Before this does anything for real search engines:**
1. Open `sitemap.xml` and replace every `https://REPLACE-WITH-YOUR-DOMAIN.com` with your real deployed domain, the sitemap spec requires absolute URLs, so it's inert until you do this
2. `robots.txt` already points at `sitemap.xml` correctly and needs no changes

---

## 🚀 Performance

- Every image below the fold uses `loading="lazy" decoding="async"` (13 images across the site); the logo, which is above the fold on every page, correctly stays eager
- `htmlpictures/` was audited and re-compressed this pass: **30MB → 12MB**. The worst single offender was a 9.4MB, 5248×2944px DSLR photo used as a small ~400px card background: resized and re-encoded down to 178KB with no visible quality loss. Several page-preview screenshots were converted from lossless PNG to high-quality JPEG for the same reason (OG images get recompressed by social platforms anyway, so there's no benefit to serving them lossless)
- `will-change: transform` on the homepage's continuously-animating ticker, so it runs on the compositor thread instead of repainting every frame
- Two Google Fonts `preconnect` hints (`fonts.googleapis.com` *and* `fonts.gstatic.com`, the second with `crossorigin`): the font files themselves are served from the second domain, and skipping that preconnect is a common miss that costs a full extra DNS+TLS round trip
- Font Awesome is loaded with an SRI `integrity` hash and `crossorigin="anonymous"`

**Still open, if you want to push further:** the three remaining `.webp` images over 500KB (`Altit-Fort`, `Carved-stupas`, `Swat-Valley`) are already in an efficient format at reasonable dimensions for their use as hero/card backgrounds, further gains there would be marginal. `htmlpictures/homepage-desktop.png` (1.3MB) isn't referenced anywhere in the codebase; it's safe to delete if you don't need it for something outside the site itself.

---

## 📬 Making the Forms Real

Both the booking form (`contact.html`) and the newsletter form (`index.html`) are fully wired to submit: they're just pointed at a placeholder endpoint right now:

```html
<form id="bookingForm" action="https://formspree.io/f/YOUR_FORM_ID" method="POST" novalidate>
```

The JS in `main.js` already does a real `fetch()` POST to whatever's in that `action` attribute, and only falls back to the demo success message if that request fails, which right now it always will, since `YOUR_FORM_ID` isn't real.

**To make it actually send emails, no other code changes needed:**
1. Create a free account at [formspree.io](https://formspree.io)
2. Create a new form, copy the endpoint it gives you (`https://formspree.io/f/xxxxxxxx`)
3. Replace `https://formspree.io/f/YOUR_FORM_ID` in both `contact.html` and `index.html` with that real URL
4. Done: submissions will land in your Formspree inbox (and forward to your email) immediately

Any other form backend that accepts a standard `multipart/form-data` POST and returns a 2xx status works exactly the same way: Netlify Forms, Getform, EmailJS with a small adapter, or your own serverless function.

---

## 🌐 Browser Support

Tested against current Chrome, Firefox, Safari, and Edge. Uses:
- CSS custom properties, `clamp()`, CSS Grid, `backdrop-filter` (with `-webkit-` prefix for Safari)
- `IntersectionObserver` for scroll reveal
- `fetch()` for form submission

No transpilation or polyfills: all of the above have been baseline browser features since 2020 or earlier.

---

## 🧹 Code Quality

- **Zero inline `style=` attributes** anywhere in the project. The one place that used to need them: six safety-rating bars on the Travel Guide page, each with a different fill percentage, now use plain utility classes (`.pct-55` through `.pct-88`) defined in `travel-guide.css` instead.
- `.hintrc` configures [webhint](https://webhint.io) (the linter behind the "Microsoft Edge Tools" VS Code extension) with a real target browser list and two intentional exceptions: `theme-color` and `min-height: auto` are both progressive enhancements that fail gracefully in browsers that don't support them, so they're excluded rather than removed. Everything else webhint flags is worth a look if you see it.

---

## 🖥️ Getting Started

### Option A: Direct download
1. Click the green **Code** button on GitHub → **Download ZIP**
2. Extract it
3. Double-click `index.html` to open it in your browser
4. Navigate using the top nav bar: every page works from `file://` with no server needed, since all asset paths are relative

### Option B: Clone with Git
```bash
git clone https://github.com/ahmedabbas52233-a11y/Uncharted-Travels.git
cd Uncharted-Travels
```
Then open `index.html` directly, or serve it locally:
```bash
# Python (built in on most systems)
python3 -m http.server 8000

# Node
npx serve .

# VS Code: install the "Live Server" extension,
# right-click index.html → "Open with Live Server"
```

---

## 🚢 Deployment

This is a static site: any static host works with zero configuration.

**Netlify (fastest):**
1. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag the whole project folder onto the page
3. Live in about 30 seconds, with a real URL

**GitHub Pages:**
1. Repo Settings → Pages → Source: `main` branch, `/ (root)`
2. Save: live at `https://ahmedabbas52233-a11y.github.io/Uncharted-Travels/` a minute or two later

**Vercel:** `npx vercel` from the project folder, follow the prompts.

After deploying anywhere, come back and:
- Update the `og:url` and `<link rel="canonical">` values in all 8 HTML files to your real domain
- Replace the placeholder domain in `sitemap.xml`
- Swap in a real Formspree endpoint (see above) if you want the forms to actually work

---

## 🗺️ Pages at a Glance

| Page | Purpose |
|------|---------|
| `index.html` | Landing page: hero, five-region overview, featured sites, historical timeline, testimonials, newsletter signup |
| `about.html` | Company story, team (with real photos), milestones, values, awards |
| `destinations.html` | Full destination grid sorted by province: 30+ locations across 5 regions |
| `historical-sites.html` | In-depth coverage of Taxila, Lahore Fort, Takht-i-Bahi, Mohenjo-daro, plus a full UNESCO sites reference table |
| `cultural-insights.html` | Gandhara art, Mughal architecture, Sufism, Kalash culture, regional festivals, cuisine, languages |
| `travel-guide.html` | Visa info, safety by region, transport options, budget tiers, packing lists, sample itineraries |
| `contact.html` | Multi-step booking inquiry form, FAQ accordion, emergency contact, office hours |
| `404.html` | Custom not-found page matching the site's design system |

## Contributing

Issues and pull requests are welcome. To get started:

1. Fork the repo and create a branch from `main`.
2. Open the pages in a browser and check your change on desktop and mobile widths.
3. Open a pull request that explains what you changed and why.

Not sure where to start? Open an issue describing what you would like to work on and I will help you scope it.

---

## 📄 License

MIT: see [LICENSE](LICENSE).

---

## 👤 Author

**Ahmad Abbas Hussain**
[GitHub](https://github.com/ahmedabbas52233-a11y) · [LinkedIn](https://www.linkedin.com/in/ahmadabbashussain)

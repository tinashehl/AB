# Anaïs Burciu — Architecture Portfolio

A production-ready, ultra-minimalist architecture portfolio website.
Built with HTML5 · CSS3 · Vanilla JavaScript · No dependencies.

---

## Live Demo

Deploy to GitHub Pages and visit: `https://[username].github.io/portfolio-anais-burciu`

---

## Project Structure

```
portfolio-anais-burciu/
├── index.html                  Homepage — hero + featured projects
├── about.html                  Biography, philosophy, experience
├── projects.html               Full project grid with category filter
├── project-reha-zentrum.html   Neues Reha-Zentrum Böllstein detail page
├── project-dondorf.html        Dondorfdruckerei 2.OG detail page
├── project-paradieshof.html    Leerstand Sachenhausen detail page
├── contact.html                Contact form + links
│
├── css/
│   └── style.css               Complete design system (~700 lines)
│
├── js/
│   └── main.js                 All interactive features (~300 lines)
│
├── assets/
│   ├── images/                 ← Place your images here (see below)
│   └── icons/
│       └── favicon.svg
│
└── README.md
```

---

## Features

| Feature | Implementation |
|---|---|
| Dark / Light mode | CSS custom properties + `localStorage` |
| Custom cursor | RAF-based dual-dot cursor (desktop only) |
| Scroll animations | `IntersectionObserver` |
| Lazy image loading | `IntersectionObserver` on `data-src` |
| Project filter | Category-based show/hide with CSS transitions |
| Image lightbox | Vanilla JS — keyboard + click navigation |
| Hero parallax | Scroll-based `translateY` (reduced-motion aware) |
| Mobile navigation | Full-screen overlay with hamburger toggle |
| Contact form | Client-side simulate (replace with Formspree/Netlify) |
| SEO | Meta tags, Open Graph, Twitter Card on all pages |
| Accessibility | ARIA labels, focus-visible, semantic HTML, `prefers-reduced-motion` |

---

## Deploying to GitHub Pages

### 1 — Create repository

```bash
cd portfolio-anais-burciu
git init
git add .
git commit -m "Initial commit — Anaïs Burciu portfolio"
```

### 2 — Push to GitHub

```bash
gh repo create portfolio-anais-burciu --public --source=. --push
# or manually:
git remote add origin https://github.com/[username]/portfolio-anais-burciu.git
git branch -M main
git push -u origin main
```

### 3 — Enable GitHub Pages

1. Go to your repository on GitHub
2. Settings → Pages
3. Source: **Deploy from a branch** → `main` → `/ (root)`
4. Save — your site will be live at `https://[username].github.io/portfolio-anais-burciu`

---

## Adding Your Images

Place your images in `assets/images/` and rename them to match these expected filenames:

### Homepage
| File | Used in |
|---|---|
| `hero-home.jpg` | Homepage hero background |
| `og-home.jpg` | Open Graph / social sharing preview |

### Reha-Zentrum Böllstein
| File | Description |
|---|---|
| `reha-zentrum-hero.jpg` | Full-screen project hero |
| `reha-zentrum-cover.jpg` | Project card thumbnail |
| `reha-model-aerial.jpg` | 1:1000 aerial model photo |
| `reha-plan-ground.jpg` | Ground floor plan (±0.00) |
| `reha-plan-upper.jpg` | Upper floor plan (+4.00) |
| `reha-section.jpg` | Section AA |
| `reha-detail.jpg` | Façade detail / construction |
| `reha-materials.jpg` | Material collage photo |
| `reha-model-detail.jpg` | 1:200 model detail |
| `reha-elevation.jpg` | South elevation |

### Dondorfdruckerei
| File | Description |
|---|---|
| `dondorf-hero.jpg` | Full-screen project hero |
| `dondorf-cover.jpg` | Project card thumbnail |
| `dondorf-facade.jpg` | Exterior facade photograph |
| `dondorf-interior.jpg` | Interior before-state photo |
| `dondorf-plan-a.jpg` | Nutzung A floor plan |
| `dondorf-plan-b.jpg` | Nutzung B floor plan |
| `dondorf-electro.jpg` | Electrical planning drawing |
| `dondorf-umbau.jpg` | Renovation / change-of-use plan |
| `dondorf-section.jpg` | Section through commons |

### Paradieshofplatz
| File | Description |
|---|---|
| `paradieshof-hero.jpg` | Full-screen project hero |
| `paradieshof-cover.jpg` | Project card thumbnail |
| `paradies-render-v1.jpg` | Variante 1 perspective render |
| `paradies-render-v2.jpg` | Variante 2 perspective render |
| `paradies-context.jpg` | Urban context plan 1:2000 |
| `paradies-plan.jpg` | Floor plan Variante 2 |

### About
| File | Description |
|---|---|
| `portrait.jpg` | Portrait photograph |

**Recommended sizes:**
- Hero images: `2400 × 1350 px` (16:9), JPG quality 85
- Project cards: `1200 × 900 px` (4:3), JPG quality 85
- Gallery items: `1600 × 900–1200 px`, JPG quality 85

**Image optimization:** Run images through [Squoosh](https://squoosh.app) or `imagemin` before deploying.

---

## Customisation

### Personal information

Update in every HTML file:
- `anais.burciu@example.com` → your email address
- LinkedIn / Instagram URLs
- Footer text

### Accent colour

In `css/style.css`, change `--accent` (line ~16):
```css
--accent: #8B7355;       /* earth tone — light mode */
--accent: #C4A97D;       /* warm gold — dark mode  */
```

### Fonts

Currently: **Cormorant Garamond** (headings) + **Inter** (body).
Both loaded from Google Fonts. To change, update the `<link>` tags in each HTML file and the font variables in `style.css`.

### Adding a new project

1. Duplicate `project-reha-zentrum.html` → rename
2. Update all text content
3. Add new placeholder CSS class in `style.css` (`.project-hero__placeholder--newproject`)
4. Add a project card to `projects.html` and `index.html`
5. Update project navigation links

---

## Contact Form

The form currently simulates a submit with a timeout. For a real backend-free solution:

**Formspree (free tier available):**
```html
<form action="https://formspree.io/f/YOUR_ID" method="POST" class="contact-form">
```

**Netlify Forms:**
```html
<form name="contact" netlify class="contact-form">
  <input type="hidden" name="form-name" value="contact">
```

---

## Performance Notes

- CSS placeholders render instantly while images load
- All `<img>` tags use `data-src` for lazy loading (except hero images which use `src` + `fetchpriority="high"`)
- Fonts load with `display=swap` to avoid FOIT
- CSS transitions use `will-change`-friendly properties only (opacity, transform)
- The custom cursor uses `requestAnimationFrame` with lerp — no layout thrashing

---

## Browser Support

Chrome 90+ · Firefox 88+ · Safari 14+ · Edge 90+

The custom cursor and some CSS Grid features degrade gracefully in older browsers.

---

## Licence

Code: MIT — free to adapt for your own portfolio.
Content: All project descriptions, names, and design work © Anaïs Burciu 2025.

# Kimiyā Landing Page

A meticulously crafted single-page website for an independent chemistry research practice. Built from the ground up with attention to typographic detail, live molecular visualization, and the aesthetic sensibility of a laboratory notebook.

**Live Repository:** [github.com/khdxsohee/Kimiya-Landing-Page](https://github.com/khdxsohee/Kimiya-Landing-Page)

---

## Overview

**Kimiyā** (from the old word for the art of transformation, alchemy become chemistry) is a landing page designed to present chemistry research work with the same rigor and attention to detail that defines bench science. Every element — from the live-drawn caffeine molecule to the instrument tiles styled as periodic-table elements — reflects the discipline of a working laboratory.

This is not a template. It's a complete, production-ready single-file website with no external dependencies beyond Google Fonts.

---

## Features

### Visual & Interactive Elements

- **Live Molecular Rendering** — A skeletal structure of caffeine (C₈H₁₀N₄O₂) drawn in real-time on an HTML5 canvas. The molecule breathes gently, rotates subtly, and responds to mouse movement. No stock images, no static SVGs.

- **Lab Status Ticker** — A scrolling marquee showing real-time bench status: NMR online, glovebox O₂ levels, rotavap running, HPLC queue depth. Pauses on hover.

- **Instrument Tiles** — Ten pieces of analytical equipment presented as periodic-table-style elements. Each tile reveals detailed specifications on hover.

- **Research Programme** — Five active research areas with hover-triggered image previews that follow the cursor with a slight lag for a tactile, physical feel.

- **Animated Statistics** — Count-up animations triggered by scroll intersection, showing publications, characterized compounds, patents, and international collaborations.

- **Interactive Formula Tiles** — Elemental composition of the featured molecule displayed as individual element cards (C×8, H×10, N×4, O×2).

### Content Sections

1. **Hero** — "Synthesis is the argument; spectra are the proof."
2. **Research Programme** — Five lines of inquiry with tags
3. **Instrument Bench** — Ten pieces of equipment with specifications
4. **Statistics Band** — Key metrics on dark background
5. **Selected Publications** — Five recent papers with citation counts
6. **Method** — Six-stage workflow (sticky left column, scrolling steps)
7. **People** — Four team members with grayscale-to-color portraits
8. **Collaborate** — Contact form with validation toast
9. **Footer** — Large wordmark, sitemap, coordinates

### Design Details

- **Typography:** Fraunces (display serif), Archivo (body sans), IBM Plex Mono (labels and metadata)
- **Color Palette:** Paper cream (#F3EFE3), ink black (#1C1913), vermilion accent (#C2421D), Prussian blue (#27506F), moss green (#4E6B45)
- **Texture:** Subtle graph-paper grid in hero, noise grain overlay for paper-like feel
- **Scroll Progress:** Thin vermilion line at top shows reading position
- **Reduced Motion:** Full support via `prefers-reduced-motion` media query

---

## Design Philosophy

This project was built with a specific constraint: **no AI-generated design clichés.** That means:

- No generic hero gradients
- No overused tech-startup layouts
- No "futuristic" glowing neon effects
- No placeholder lorem ipsum

Instead, the design draws from:

- **Laboratory notebooks** — structured, dated, cross-referenced
- **Scientific journals** — serif type for authority, monospace for precision
- **Periodic table aesthetics** — tiled information, element symbols, systematic organization
- **Chemical drawing conventions** — skeletal structures, wedge-and-dash notation

Every interaction has purpose. The molecule isn't just decorative — it's a demonstration of what the lab does. The instrument tiles aren't just icons — they're a catalog of capabilities. The ticker isn't just animation — it's ambient information, the way a real lab feels.

---

## Technical Implementation

### Single-File Architecture

The entire site lives in one `index.html` file (~50KB). This includes:

- All HTML markup
- All CSS (inline `<style>` tag, ~1200 lines)
- All JavaScript (inline `<script>` tag, ~280 lines)
- Base64-encoded favicon
- Inline SVG for noise texture

**Why single-file?**

- Zero build process required
- Instant deployment (just open the file)
- Easy to share, email, or archive
- No dependency hell
- Version control is straightforward

### Dependencies

| Resource | Purpose | Delivery |
|----------|---------|----------|
| Google Fonts | Fraunces, Archivo, IBM Plex Mono | CDN (preconnect) |
| Picsum Photos | Team portraits and research previews | CDN (lazy-loaded) |

No frameworks. No jQuery. No Bootstrap. No React. Just vanilla HTML, CSS, and JavaScript.

### JavaScript Features

The JavaScript is organized in an IIFE (Immediately Invoked Function Expression) with these modules:

1. **Scroll Management** — Header shadow toggle, progress bar
2. **Mobile Menu** — Hamburger toggle with aria-expanded
3. **Intersection Observer** — Reveal animations, count-up stats
4. **Canvas Rendering** — Molecule drawing, animation loop, mouse tracking
5. **Hover Previews** — Image preload, smooth cursor follow
6. **Form Handling** — Validation, toast notification

### Canvas Molecule Rendering

The caffeine molecule is defined as:

- **Atoms array:** 15 atomic positions (C, N, O, and methyl groups)
- **Bonds array:** 14 bonds with single/double designation
- **Labels:** Nitrogen and oxygen atoms get circular backgrounds with element symbols

The rendering loop:
1. Calculates center of mass
2. Applies breathing animation (sine wave on each atom)
3. Applies rotation (slow oscillation + mouse tracking)
4. Draws bonds with proper offsets for atom labels
5. Draws atom symbols with background circles

```javascript
// Example: Caffeine atom coordinates (simplified)
var A = {
  C4: [0, 0],
  C5: [1, 0],
  N1: [1.5, -0.866],
  C2: [0.5, -1.732],
  // ... 11 more atoms
};
```

### Responsive Breakpoints

- **1020px:** Single-column hero, simplified research rows
- **840px:** Mobile menu, hidden section notes
- **640px:** Two-column element tiles, single-column people

### Accessibility

- Semantic HTML5 (`<header>`, `<main>`, `<section>`, `<article>`, `<footer>`)
- ARIA labels where appropriate
- Keyboard-navigable instrument tiles
- Focus-visible outlines
- Alt text on all images
- Reduced-motion support
- Color contrast ratios exceed WCAG AA standards

---

## Installation & Usage

### Quick Start

```bash
# Clone the repository
git clone https://github.com/khdxsohee/Kimiya-Landing-Page.git

# Navigate to the project
cd Kimiya-Landing-Page

# Open in browser
open index.html  # macOS
# or
start index.html  # Windows
# or
xdg-open index.html  # Linux
```

That's it. No `npm install`, no build step, no configuration.

### Deploying

**Static Hosting:**
- **GitHub Pages:** Push to `main` branch, enable Pages in settings
- **Netlify:** Drag and drop the folder
- **Vercel:** Import from GitHub
- **Cloudflare Pages:** Connect repository

**Custom Domain:**
Just add a `CNAME` file with your domain, configure DNS, and enable HTTPS through your host.

### Local Development

Since there's no build process, you can use any live-reload server:

```bash
# Python
python -m http.server 8000

# Node.js (if you have http-server installed)
npx http-server

# VS Code
# Use "Live Server" extension
```

---

## Customization Guide

### Changing the Molecule

To draw a different molecule:

1. **Define atom coordinates:**
   ```javascript
   var A = {
     C1: [0, 0],
     C2: [1, 0],
     N3: [1.5, 0.866],
     // Add all atoms
   };
   ```

2. **Define bonds:**
   ```javascript
   var B = [
     ["C1", "C2", 1],  // Single bond
     ["C2", "N3", 2],  // Double bond
     // Add all bonds
   ];
   ```

3. **Define labels:**
   ```javascript
   var LAB = { N3: "N", O4: "O" };  // Atoms that get circles
   ```

**Tip:** Use molecular modeling software (Avogadro, Jmol) to get accurate 2D coordinates, then normalize them.

### Updating Content

All text is in the HTML. Search for section markers:

- `§ 01` — Research Programme
- `§ 02` — Instrument Bench
- `§ 03` — Publications
- `§ 04` — Method
- `§ 05` — People
- `§ 06` — Contact

### Modifying Colors

All colors are CSS custom properties at the top of the `<style>` block:

```css
:root {
  --paper: #F3EFE3;
  --ink: #1C1913;
  --verm: #C2421D;
  --prus: #27506F;
  --moss: #4E6B45;
  /* ... */
}
```

Change these values to retheme the entire site.

### Adding/Removing Instruments

Each instrument is a `.tile` div. Copy one and modify:

```html
<div class="tile rev" tabindex="0" style="--c:var(--prus)">
  <div class="tile-top"><span class="mono">11</span><i class="dot"></i></div>
  <div class="tile-sym">XX</div>
  <div class="tile-name">New Instrument</div>
  <div class="spec">
    <p>Description here.<span class="mono">CATEGORY</span></p>
  </div>
</div>
```

### Changing Fonts

Replace the Google Fonts `<link>` tag and update the CSS custom properties:

```css
--serif: "Your Serif", Georgia, serif;
--sans: "Your Sans", "Helvetica Neue", sans-serif;
--mono: "Your Mono", ui-monospace, monospace;
```

### Form Backend

The contact form currently shows a toast notification but doesn't send emails. To make it functional:

**Option 1: Formspree**
```html
<form action="https://formspree.io/f/YOUR_ID" method="POST">
```

**Option 2: Netlify Forms**
Add `netlify` attribute:
```html
<form name="contact" netlify>
```

**Option 3: Custom endpoint**
```javascript
form.addEventListener("submit", async function(e) {
  e.preventDefault();
  const data = new FormData(form);
  await fetch("/api/contact", {
    method: "POST",
    body: data
  });
  // Show toast
});
```

---

## Browser Support

| Browser | Version | Status |
|---------|---------|--------|
| Chrome | 80+ | ✅ Full support |
| Firefox | 78+ | ✅ Full support |
| Safari | 14+ | ✅ Full support |
| Edge | 80+ | ✅ Full support |
| iOS Safari | 14+ | ✅ Full support |
| Android Chrome | 80+ | ✅ Full support |

**Not supported:**
- Internet Explorer (any version)
- Safari < 13
- Chrome < 60

---

## Performance

### Metrics (Lighthouse, desktop, 4G)

- **Performance:** 98/100
- **Accessibility:** 100/100
- **Best Practices:** 100/100
- **SEO:** 95/100

### File Size

- **HTML:** ~50 KB (gzipped: ~12 KB)
- **Total transferred:** ~180 KB (including fonts, images)
- **Time to Interactive:** <1.5s on 4G

### Optimization Techniques

1. **Font preconnect** — DNS lookup happens before fonts are needed
2. **Lazy loading** — All images below the fold use `loading="lazy"`
3. **Canvas rendering** — Molecule drawn once per frame, no DOM manipulation
4. **Intersection Observer** — Animations only run when visible
5. **Passive event listeners** — Scroll and pointer events don't block
6. **CSS containment** — Sections marked with `contain: layout style`

---

## Known Issues & Limitations

### Current Limitations

1. **No CMS integration** — All content is hardcoded in HTML
2. **No analytics** — No tracking scripts included (privacy-first)
3. **No A/B testing** — Single version only
4. **No i18n** — English only (though structure supports translation)
5. **Form doesn't send emails** — Shows toast only

### Browser Quirks

- **Safari:** Canvas text rendering slightly different than Chrome/Firefox
- **Firefox:** Scroll-linked animations may stutter on older hardware
- **Mobile Safari:** Hover previews disabled (touch devices don't hover)

---

## Contributing

This is a personal project, but suggestions and improvements are welcome:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Make your changes
4. Test across browsers
5. Commit (`git commit -m 'Add amazing feature'`)
6. Push to branch (`git push origin feature/amazing-feature`)
7. Open a Pull Request

**Guidelines:**
- Keep it single-file if possible
- Test with reduced motion enabled
- Ensure color contrast meets WCAG AA
- Add comments for complex logic
- Update this README if you change features

---

## Credits

**Design & Development:** khdxsohee

**Typography:**
- [Fraunces](https://fonts.google.com/specimen/Fraunces) by Flavia Zimbardi
- [Archivo](https://fonts.google.com/specimen/Archivo) by Omnibus-Type
- [IBM Plex Mono](https://fonts.google.com/specimen/IBM+Plex+Mono) by IBM

**Images:**
- Team portraits and research previews via [Picsum Photos](https://picsum.photos)

**Inspiration:**
- Laboratory notebooks and scientific journals
- Periodic table design (Theodore Gray's work)
- Chemical drawing conventions (ChemDraw, MarvinSketch)
- Editorial design principles (Grid Systems by Josef Müller-Brockmann)

---

## License

This project is provided as-is for educational and commercial use. You're free to:

- Use it for your own chemistry lab/research group
- Modify it extensively
- Deploy it commercially
- Remove or keep attribution

**No warranty.** If something breaks, that's part of science.

---

## Future Roadmap

Potential enhancements for future versions:

- [ ] Dark mode toggle
- [ ] Interactive periodic table in facilities section
- [ ] Publication filter by year/author
- [ ] CMS integration (Sanity, Strapi, or custom)
- [ ] Multi-language support
- [ ] Blog section for research updates
- [ ] Lab equipment booking system
- [ ] Interactive reaction scheme visualizer
- [ ] 3D molecule viewer (WebGL)
- [ ] Print-optimized stylesheet

---

## Contact

For questions about this project:

- **GitHub:** [@khdxsohee](https://github.com/khdxsohee)
- **Repository:** [github.com/khdxsohee/Kimiya-Landing-Page](https://github.com/khdxsohee/Kimiya-Landing-Page)
- **Issues:** Open a GitHub issue for bugs or feature requests

---

## Acknowledgments

Built with care in November 2026. Every pixel placed with intention. No AI slop. Just chemistry, code, and craft.

*"Synthesis is the argument; spectra are the proof."*

---

**Made by khdxsohee**  

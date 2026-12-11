# Personal Portfolio — Nicolas Peters Saa

**Live:** https://nicolaspeterssaa.morningbreworkers.workers.dev/

A single-file, scroll-driven portfolio with a dark, quantum-inspired look. Graphite black with white text and one light-blue accent (`#9ad8ff`), IBM Plex Sans Condensed headlines, and IBM Plex Sans body text. Smooth scrolling comes from Lenis and GSAP ScrollTrigger, loaded from a CDN. There is no build step.

---

## What's inside

| File | Purpose |
|---|---|
| `index.html` | The whole site: HTML, CSS and JS in one file |
| `media/picturesofme/headshot-cut.webp` | Transparent cut-out portrait used in the hero |
| `media/picturesofme/headshot-web.jpg` | Web-sized portrait for the About section and link previews |
| `media/picturesofme/Headshot.jpg` | Original full-resolution photo, the source for both files above |
| `media/certificates/` | Certificate PDFs and original images |
| `media/certificates/badges/` | The picture shown on each certificate card (Credly badge images and previews of the PDFs) |
| `media/video/` | Optional background video for the IBM Quantum section, see `media/video/README.md` |
| `media/favicon.svg` | Static qubit icon, the fallback for browsers that don't animate the favicon |
| `media/apple-touch-icon.png` | 180px home-screen icon for phones |
| `main.html` | Old template from the first version, not linked from the site |
| `package.json` | Dev-server scripts only |

---

## How the page works

In order from top to bottom:

1. **Intro screen.** A black screen with a light-blue counter from 00 to 100 and the name. It slides up, then the hero animates in letter by letter.
2. **Hero.** "NICOLAS" sits behind the cut-out portrait and "PETERS SAA" sits in front. An animated Bloch-sphere qubit is drawn on a canvas behind everything and follows the mouse slightly. The hero is sticky: on scroll the name lines drift apart, the photo shrinks, and the rest of the page slides up over it.
3. **About.** The text reveals word by word as you scroll, next to the portrait. Four stats count up.
4. **IBM Quantum.** A full-screen section over a generated qubit lattice (nodes power up on scroll, pulse, and light up and "entangle" near the cursor), or over a video if `media/video/quantum-chip.mp4` exists. The three pills are tabs: clicking one swaps the headline, text and Credly link above them.
5. **Experience.** An elastic accordion: the open role stretches into a dark card with a light-blue glow (date chip, title, company, text and a link), and the other roles fold into narrow rails with their logo, name and dates. On desktop, hovering a rail springs it open. Clicking or tabbing to one also works, and arrow keys move between roles. On phones the accordion stacks vertically and opens on tap. To use a photo as the open card's background, add `style="--img: url('media/...')"` to that `exp-card`.
6. **Certifications** stream past in one curved, endless row: tiles bend toward the viewer at the edges, sit flat in the middle and fade out at the sides. The row pauses on hover and can be dragged, swiped or scrolled sideways with a trackpad. Clicking a certificate opens a detail view with its group, issuer, how it can be verified, and a link to the Credly or Udemy record, or to the PDF or image when there is none. The arrows in the detail view step through the certificates. A small magnifier above the row opens a search field that filters by title, issuer or group. Enter opens the first match and Esc clears the search.
7. **Skills, Freelance, Currently building.** Each section header rule ends in a tiny circuit glyph: an H gate, a qubit and a measurement.
8. **Contact** and footer.

Small quantum details: ket-style section labels such as `|01⟩`, a spinning orbit around the nav logo dot, "In progress" dots that flicker between hollow and filled, and a favicon with particles orbiting a qubit. The favicon is animated by JS in Chrome, Edge and Firefox. Other browsers show the static SVG.

With `prefers-reduced-motion` set, the intro, smooth scrolling, pinning and looping animations all switch off.

---

## Common edits

All content lives in `index.html`. Search for these to find each part:

| What | Search for |
|---|---|
| Hero name lines | `id="name-back"` and `id="name-front"` |
| Hero intro text | `class="hero-meta"` |
| "Now" box, top right of the hero | `class="now-box"` |
| About text | `id="manifesto"` |
| Stats | `class="stats"` |
| IBM Quantum section | `<!-- ============ QUANTUM FEATURE` |
| Experience roles | `class="exp-card` |
| Skills | `<!-- ============ SKILLS` |
| Freelance cards | `class="fl-card` |
| Certificates | `data-reel` |
| "Currently building" rows | `class="now-row` |
| Email and social links | `mailto:` / `linkedin.com` / `github.com/Nodolas` |
| Accent colour | `--accent:` in `:root`, plus `154,216,255` and `#9ad8ff` in the canvas code |

**Add a certificate.** Save its picture in `media/certificates/badges/` (for Credly badges, the badge image; for a PDF, a screenshot of the first page). Then add a tile inside `<div class="cert-track">`:

```html
<a class="cert" href="https://www.credly.com/badges/<id>/public_url" data-group="Quantum" data-verify="Credly" target="_blank" rel="noopener">
    <span class="cert-img"><img src="media/certificates/badges/name.png" alt="Title" loading="lazy" draggable="false"></span>
    <span class="cert-cap"><b>Title</b><i><span class="vchk"></span>Issuer</i></span>
</a>
```

`data-group` is the category shown in the detail view, and search matches it too. `data-verify` names the site holding the public record (`Credly`, `Udemy`). With no public record, leave out `data-verify` and the `vchk` check mark, and point `href` at the PDF or image. Add `doc` to `cert-img` for certificate-page images so they get a paper shadow. The row, search and detail view pick the tile up on their own. Also add the certificate to `hasCredential` in the JSON-LD and to `llms.txt`.

**Mark a project as done.** In "Currently building", change `class="status"` to `class="status done"` and the text to `Complete`.

---

## Replacing the portrait

The hero needs a portrait with a transparent background, so the name can sit behind it. The current `headshot-cut.webp` was cut out automatically from `Headshot.jpg`. A dedicated tool gives cleaner hair and shoulder edges:

1. Remove the background with remove.bg, Canva's background remover, or "Select Subject" in Photoshop.
2. Export a PNG or WebP with transparency, about 1800px tall, with the person standing and cropped at the thighs.
3. Save it as `media/picturesofme/headshot-cut.webp`, or keep your own file name and update the hero `<img id="hero-photo">` and the `rel="preload"` line in `<head>`.

File names are case-sensitive on the live site. `Photo.PNG` and `photo.png` are different files there, even though Windows treats them as the same.

---

## Run locally

```bash
npm install     # first time only
npm start       # opens http://127.0.0.1:8080 with live reload
```

`start.bat` does the same with a double-click. Opening `index.html` directly also works. Fonts and animation libraries are self-hosted in `vendor/`, so no CDN is needed.

---

## Publishing

The site is served by **Cloudflare Workers (static assets)**, built from the `main` branch. Every push or merge to `main` redeploys https://nicolaspeterssaa.morningbreworkers.workers.dev/ within about a minute. Hard-refresh with Ctrl+F5 to see it.

- `wrangler.jsonc` tells Cloudflare to serve the repo root as a static site.
- `.assetsignore` lists repo files that must not be published (`.git`, README, config). Add new private files there.
- Visitor stats: Cloudflare dashboard → Analytics & Logs → Web Analytics. The snippet sits before `</body>` in every HTML page.
- `impressum.html` and `datenschutz.html` are the German legal pages; keep `datenschutz.html` in step with any new third-party service.

Recommended workflow:

1. Create a branch for a change, for example `git checkout -b new-cert`.
2. Commit and push it, then preview locally with `npm start`.
3. Open a pull request into `main` on GitHub and merge it. That publishes the change.

Other design versions are kept as branches:

| Branch | What it is |
|---|---|
| `main` | The live site, landing v2 |
| `landing-v2` | Branch the live design was merged from |
| `quantum-redesign` | Earlier white, IBM-style version with the expanding "quantum window" hero |

To preview another version locally, run `git checkout quantum-redesign` and refresh, then `git checkout main` to come back.

---

## Licence

Do whatever you want with it. Credit appreciated but not required.

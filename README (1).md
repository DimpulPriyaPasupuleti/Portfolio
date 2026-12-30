# Dimpul Priya Pasupuleti — Developer Portfolio

A modern, responsive personal developer portfolio built with semantic HTML, Vanilla CSS, and modular JavaScript. Zero build steps required.

## Quick Structure

- `index.html` — Semantic layout, SEO metadata, Open Graph tags, JSON-LD schema, and modal shells.
- `styles.css` — Dark navy/charcoal design system with subtle indigo-blue accents and responsive breakpoints.
- `data.js` — Single source of truth for all profile details, education, skills, projects, certifications, hackathons, experience, and ecosystem entries.
- `app.js` — Renders sections dynamically from `data.js`, handles search/filtering, modals, resume preview/print, and contact form validation.
- `assets/` — Portrait photo and optimized project artwork.

## Easy Updates (in `data.js`)

1. **Email Address**: Update `profile.email` and set `profile.isEmailPlaceholder: false`.
2. **Resume PDF**: Place your actual PDF at `assets/resume.pdf` and set `profile.hasResumePdf: true`. Until then, **Download Resume** opens an ATS-friendly preview built from your portfolio data with a one-click PDF print/save button.
3. **Meta AI Dashboard**: Replace the `meta-ai-dashboard` entry in `projects` with your verified summary, features, stack, screenshots (in `assets/`), and set `isPlaceholder: false`.
4. **GitHub Repository Links**: Add exact repo URLs to each project's `repoUrl` field.
5. **NPTEL Certificates**: Replace `nptel-cert-1` and `nptel-cert-2` in `certifications` with exact verified titles, completion dates, and credential links (`isPlaceholder: false`).
6. **Deloitte / Forage Job Simulations**: Add exact simulation titles, issuers, completion dates, and links.
7. **Certificate Previews**: Add image paths to `previewImage` inside any certification entry to display actual certificates/badges in the detail modal.

## Run Locally

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

# Naveen Prasad M

Personal profile and CV-style page for **Naveen Prasad M**, an Assistant System Analyst in Bangalore with 4.5 years of IT experience, 3.5 of them on SAP FICO (FI-CO) at Tata Consultancy Services.

**Live site: https://ramrathna-git.github.io/**

## Overview

A single-page, responsive site that presents the profile as a polished, modern experience:

- Glassmorphism hero with an animated aurora background and a monogram card
- Animated KPI counters (years in IT, SAP FICO years, customer awards, FI/CO areas)
- About, skills, work timeline (Tata Consultancy Services and Vee Technologies), interests and contact sections
- Interactions: cursor spotlight, 3D card tilt, scroll reveals, scroll progress bar, mobile menu
- Responsive down to 320px: backdrop layer is clipped so it cannot widen the page, nav collapses to a 44px touch-target menu, stats go single-column below 400px
- Reduced-motion support, no-JS fallback, and mobile-first layout down to ~360px

## Pages

| Section | Anchor |
| --- | --- |
| About | `#about` |
| Skills | `#skills` |
| Experience | `#experience` |
| Interests | `#interests` |
| Contact | `#contact` |

## Stack

- HTML5, CSS3, vanilla JavaScript — no frameworks, no build step
- [Material Symbols Outlined](https://fonts.google.com/icons) for icons (decorative only, `aria-hidden`)
- [Inter](https://fonts.google.com/specimen/Inter) and [Space Grotesk](https://fonts.google.com/specimen/Space+Grotesk) for typography
- Hosted on [GitHub Pages](https://pages.github.com/) from the `main` branch, root of the repo

## Project structure

```
.
├── index.html   # the entire site: markup, styles and behaviour
├── README.md    # this file
└── .nojekyll    # empty file; disables Jekyll processing
```

No dependencies to install and no build output. Everything is static.

## Editing

Open `index.html` and change text or CSS custom properties. Useful `:root` variables live at the top of the `<style>` block: `--accent`, `--accent-2`, `--accent-3`, `--radius`, and the glass/shadow tokens.

- To change the name, the email or any copy, search the file for the text.
- Every content section is a `<section>` with an `id` used by the in-page nav.
- Icons come from Material Symbols ligature names (for example `location_on`, `verified_user`). Add a `<span class="ms" aria-hidden="true">icon_name</span>`.

## Local preview

From this folder:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000/ — no server-side logic, so any static server works.

## Deployment

The site is deployed by pushing to `main`:

```bash
git add -A
git commit -m "Update profile"
git push
```

GitHub Pages rebuilds and publishes the change. Allow a minute before the live URL reflects it.

## Accessibility and performance

- WCAG AA contrast for body text (4.5:1) and large text (3:1)
- Visible focus rings, a skip link to main content, semantic landmarks and headings
- Icons are decorative; interactive controls carry their own accessible names
- `prefers-reduced-motion` disables animation and reveals all content immediately
- Backdrop blur is limited to small surfaces and is never animated
- Fallback solid backgrounds for browsers without `backdrop-filter` support

## Contact

- Email: ramrathnanaveen@gmail.com
- GitHub: [@ramrathna-git](https://github.com/ramrathna-git)

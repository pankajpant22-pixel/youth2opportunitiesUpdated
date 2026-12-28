# CLAUDE.md

Marketing site for Youth2Opportunities (Y2O). Astro, static output, deployed to Vercel. Articles come from Sanity at build time, so publishing a post needs a rebuild.

## Layout
- `src/pages/`: one `.astro` file per page. `build.format: "file"` emits `about.html` etc.; Vercel `cleanUrls` serves them without `.html`.
- `src/pages/insights.astro` lists articles. `src/pages/insights/[slug].astro` renders a post; `category/` and `author/` hold the listing pages. `src/pages/insights/research.astro` is the research page.
- `src/components/`: `Nav.astro` and `Footer.astro`, plus the Portable Text renderers (image, link, FAQ, callout, table).
- `src/nav.ts`: main navigation items. `src/site.ts`: site name, logo, social links (keep in step with `public/assets/social.js`).
- `src/sanity/`: data loading (`posts.ts`) and the Studio schema.
- `src/styles/base.css` holds shared styles and brand variables; `src/styles/pages/` holds per-page styles.
- `vercel.json`: redirects. `/blog` and `/research` redirect to `/insights` and `/insights/research`.

## Content rules
- Only describe product features that are live. Confirm with the product lead before adding a claim.
- Section names are locked: Insights, Growth Opportunities.
- One brand line per graphic or hero: "Every effort matters.", "Track it. Verify it. Carry it forward." or "Explore. Build. Grow."
- Every statistic links to its public source.

## Dates
`formatDate` formats in America/Toronto time; Vercel builds run in UTC.

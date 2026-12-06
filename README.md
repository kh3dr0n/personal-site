# personal-site

Static Astro site: blog, tutorials, CV.

## Local development

```
npm install
npm run dev      # dev server
npm test         # unit tests
npm run build    # build into dist/
npm run check:dist   # post-build checks (run after build)
```

## Writing a post

Create `src/content/blog/<slug>.md`:

```md
---
title: My post
description: One-line summary.
date: 2026-12-04
tags: [kotlin, android]
draft: false
---

Content here.
```

Set `draft: true` to keep it out of the build.

## Adding a tutorial and chapters

```
src/content/tutorials/<tutorial-slug>/
  index.md          # tutorial overview
  01-first-chapter.md
  02-second-chapter.md
```

`index.md`:

```md
---
title: Tutorial title
description: What it covers.
level: beginner   # beginner | intermediate | advanced (optional)
tags: [kotlin]
---
```

Each chapter (`NN-name.md`) needs:

```md
---
title: Chapter title
order: 1
---
```

## Enabling the CV PDF download

1. Export a PDF of the CV that contains no email address (the post-build check fails on emails in text files).
2. Put it in `public/`, for example `public/cv.pdf`.
3. In `src/data/cv.yaml` set `pdf: /cv.pdf`.

The download button on `/cv/` appears once `pdf` is set.

## Deploying

The site is served at https://marwen.me by Cloudflare Workers (static assets). Cloudflare builds every push from GitHub:

- Build command: `npm run build`
- Deploy command: `npx wrangler deploy` (reads `wrangler.jsonc`, which serves `dist/`)
- Build variables: `SITE_URL=https://marwen.me`, `NODE_VERSION=24`

Pushes to other branches get preview deployments. The GitHub workflow (`.github/workflows/ci.yml`) runs the tests, the build and the dist checks on pushes to `main` and on pull requests. It does not deploy.

`www.marwen.me` redirects to the bare domain with a Cloudflare Redirect Rule.

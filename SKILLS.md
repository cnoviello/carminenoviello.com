# Project Skills — carminenoviello.com

This file captures the reusable knowledge inferred from the project files and its Codex conversations. Use it as operational guidance when writing, editing, reviewing, or publishing content for this site.

## Project identity

`carminenoviello.com` is Carmine Noviello's personal publication. It is not intended to be a high-volume content site. Its purpose is to make his point of view visible through useful, durable articles grounded in professional experience.

The current positioning is expressed by:

- site title: **Carmine Noviello**;
- subtitle: **A blog about products and technology in the age of AI**;
- focus: product management, technology, AI, digital trust, and the decisions required to build useful, robust, viable products;
- professional perspective: the intersection of business, product development, technology, and organisational capability;
- continuity with the past: the technical archive and *Mastering STM32* remain valuable evidence of Carmine's engineering background.

Do not erase or disguise the site's technical history. Present it as the foundation of a professional evolution from hands-on engineering toward product and business leadership.

## Editorial skill

### Language and voice

Write new public-facing articles in English unless the user explicitly requests another language.

Prefer a first-person, reflective voice. The strongest articles normally begin with a real situation, decision, constraint, or change of mind and then develop its broader implications. The tone should be thoughtful, candid, technically informed, and willing to acknowledge uncertainty.

Avoid:

- generic thought-leadership prose;
- inflated claims about AI or management;
- presenting an internal observation as a universal law;
- confusing a prototype review with user validation;
- treating implementation speed as proof that a product is useful or commercially viable;
- publishing merely to maintain a schedule.

When an idea is still exploratory, delimit the claim explicitly with formulations such as “in my experience”, “in our organisation”, or “what I am testing”.

### What makes an article worth publishing

Look for at least one substantive contribution:

- a decision that changed after evidence or direct experience;
- a counterintuitive conclusion;
- a useful failure or limitation;
- a concrete organisational change;
- a trade-off among customer value, commercial goals, technical constraints, and organisational capacity;
- an unresolved question whose boundaries are clearly explained.

AI-assisted prototyping is usually a premise, not the distinctive thesis. The stronger question is how cheaper experimentation changes what reaches the backlog, how decisions are made, and how product and engineering work together. Keep exploration, technical feasibility, user validation, and production delivery conceptually separate.

### Editorial themes

Use these as overlapping lenses rather than rigid categories:

1. Product strategy and business sustainability.
2. People, teams, skills, and organisational capability.
3. Decision-making and execution across Product, Engineering, Sales, and Operations.
4. Growth, legacy systems, digital trust, PKI, and AI-driven transformation.

The recurring editorial question is:

> How do we create the conditions for a product to become a sustainable business?

Articles related to *Beyond the Roadmap* must stand on their own. Do not turn the blog into a sequence of book excerpts or promotional previews.

### Recommended article shape

Adapt the structure to the subject, but prefer this narrative progression when it fits:

1. A concrete episode or decision.
2. The assumption that existed before it.
3. What the evidence, prototype, or outcome revealed.
4. The wider product or organisational consequence.
5. Limits, counterarguments, or unresolved risks.
6. The decision, experiment, or question that follows.

Do not draft a complete article when the user asks only for ideation, critique, or structure. When reviewing a thesis, challenge it constructively instead of agreeing by default.

### Accuracy and sources

Verify current claims about companies, products, regulations, AI models, market data, or software behavior before publication. Prefer primary sources and link them near the supported claim.

Distinguish clearly between:

- facts supported by a source;
- Carmine's direct experience;
- interpretation or inference;
- hypotheses that still require validation.

## Hugo content skill

### Source of truth

Edit source files, never generated output.

- Current articles: `content/posts/<slug>/index.md`
- Historical articles: `content/legacy/<slug>/index.md`
- Site configuration: `hugo.toml` and `config/_default/`
- Local templates: `layouts/`
- Local styles: `assets/css/`
- Static files: `static/`
- Structured CV content: `data/cv.yaml`
- Generated site: `public/` — do not edit manually
- Upstream theme submodule: `themes/stacknote/` — treat as read-only unless the user explicitly requests a theme change

When customising the theme, inspect the upstream implementation and create the corresponding override under the repository-level `layouts/` or `assets/`. Keep the theme submodule clean so upstream updates remain manageable.

### New article convention

Use a page bundle under `content/posts/`. Start from `archetypes/posts.md` and retain only fields that serve the article. A typical front matter block is:

```toml
+++
title = "Article title"
slug = "article-slug"
date = "YYYY-MM-DDTHH:MM:SS+02:00"
lastmod = "YYYY-MM-DDTHH:MM:SS+02:00"
draft = true
description = "A concise, specific summary for readers and search results."
categories = []
tags = []
showToc = true

[cover]
image = ""
alt = ""
hiddenInSingle = false
+++
```

Use meaningful descriptions and image alt text. Keep taxonomies selective; do not create near-duplicate tags. Confirm the parameter names already used by the relevant layout before introducing a new one, because older content may contain legacy names.

Store article-specific images beside the article when they belong only to that page. Use `assets/images/` for images processed by Hugo and `static/` for files that must be copied unchanged or served from a stable path.

### Legacy and URLs

Preserve historical content and inbound links whenever possible.

- Keep legacy material in `content/legacy/`.
- Preserve original dates and useful metadata.
- When moving or renaming content, add `aliases` for previous public URLs.
- Keep `/posts/` and `/legacy/` visually distinct.
- A tag can appear in both “Current articles” and “Legacy articles” while retaining one canonical tag URL.

Do not modernise an old technical article merely to make it fit the new positioning. If instructions are obsolete, prefer a visible contextual note over silently rewriting history.

### Layout and styling

Keep custom CSS scoped to the feature or page being changed. Reuse the existing files such as `header.css`, `about.css`, `book.css`, `cv.css`, `callouts.css`, and `tags.css` when appropriate.

Before changing a visual rule:

1. inspect both the local override and the theme rule;
2. identify the actual winning selector and inherited spacing;
3. apply the narrowest selector that solves the problem;
4. check desktop, mobile, and print behavior when relevant.

Load page-specific styles conditionally where the project already does so. Avoid adding a global rule to solve a local layout problem.

### Site-specific components

- The header subtitle comes from `params.siteSubtitle`; it is visually separate from the SEO page title.
- The CV page is generated from `data/cv.yaml` and has screen and A4 print layouts. Update the data file rather than duplicating CV facts in templates.
- The About page links to the CV through the `cv-link` shortcode.
- The `callout` shortcode is available for contextual notices, including the Legacy archive warning.
- Google Analytics is configured through Hugo's `[services.googleAnalytics]`; do not add a duplicate tracking snippet.

## Verification skill

Before considering a source or layout change complete:

1. Review the focused diff and confirm no unrelated user changes were overwritten.
2. Run `git diff --check`.
3. Run a Hugo build without rewriting the tracked `public/` directory:

   ```sh
   hugo --renderToMemory --noBuildLock --panicOnWarning
   ```

4. For changes that require inspecting generated HTML or CSS, build into a temporary directory and examine the relevant output:

   ```sh
   build_dir=$(mktemp -d /private/tmp/carminenoviello-hugo.XXXXXX)
   hugo --minify --panicOnWarning --destination "$build_dir"
   ```

5. For visual changes, preview the affected page at representative desktop and mobile widths. Also verify print output for CV changes.
6. Report what was verified and identify anything that still needs checking after deployment, such as analytics Realtime data.

The GitHub Actions workflow builds with Hugo Extended and deploys `public/` to GitHub Pages on pushes to `main`. Local success is necessary but does not replace checking the deployment when the user requests publication.

## Git and publishing skill

Inspect `git status`, the focused diff, the current branch, and the remote before committing. Preserve unrelated or pre-existing changes.

Keep commits cohesive and use short imperative messages that describe the outcome. Do not commit or push unless the user explicitly asks. When asked to publish:

1. verify the intended changes;
2. run the validation checks;
3. create a focused commit;
4. push the current intended branch, normally `main`;
5. confirm the commit identifier and repository state.

Do not commit generated preview output or accidental `.DS_Store` files.

## Completion standard

A task is complete when the requested editorial or technical outcome is present in the source of truth, existing behavior and historical URLs have been preserved where relevant, Hugo builds cleanly, and the user is told whether the work is only local, committed, or published.

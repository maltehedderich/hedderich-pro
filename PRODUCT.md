# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

**Primary: would-be product builders.** Engineers and developers who want to build and own a product with AI. They come to decide whether Malte is worth following: is he actually shipping, and are his lessons real?

**Secondary:** people weighing an opportunity, such as a role, consulting or a collaboration, and visitors curious about one of the products. The same evidence serves them, but the site is written for builders first.

## Product Purpose

hedderich.pro is Malte Hedderich's personal site. It shows that he builds, sells and runs his own products with AI, and turns that evidence into a follow.

Success means:

- **Follows**, the primary conversion: LinkedIn first, X second. The homepage hero offers only follow buttons as actions.
- **Inbound opportunities** through the contact channels.
- **Traffic to the products**, which link out to their own sites.

Article readership was not chosen as a measure of success. The writing supports credibility; it is not a goal in its own right.

## Positioning

Malte is an AI engineer who builds, sells and runs his own products with AI. Four have launched since August 2024, each with a dated first commit and launch date. He reports what he learns with real numbers, misses included.

Two facts together are hard to copy. By day he leads teams that build production LLM applications at Accenture. After hours he runs the whole product loop himself: building, selling and running.

## Operating Context

- Short lessons are published on LinkedIn (the primary channel) and X. The site holds the record behind them: the products, the long-form writing and the background.
- The blog at `/blog/` keeps long-form technical pieces: agents, agent memory, DSPy prompt optimization, scikit-learn pipelines, Q-learning. They moved from blog.hedderich.pro (each post records its `legacyUrl`). Build, sell and run lessons go to social, not the blog.
- The products are built after hours, alongside the Accenture role.
- Content lives in the repo. Posts are Markdown in `src/lib/content/blog/published/`. The project list, hero lessons and channels are written into `src/routes/+page.svelte`. The wording of the hero lessons comes from `profile.md` in the separate social-media repo.
- The repo contains no analytics.

## Capabilities and Constraints

- Fully static SvelteKit (`adapter-static`), deployed to Cloudflare Pages from GitHub Actions with Wrangler. Every route prerenders. Build-time endpoints generate the share images and the sitemap. No server runtime, form actions, auth or sessions unless explicitly requested.
- Stack: TypeScript, Svelte 5 (runes), Tailwind CSS v4, mdsvex and bun, with tasks run through mise.
- Routes: home (`/`), the blog index (`/blog/`), posts (`/blog/[slug]/`), an error page, a standalone 404, build-time share cards (`/og/…`) and `sitemap.xml`.
- The email address is encrypted in the page and decrypted in the browser. Without JavaScript, the email entry hides and the writing list's expand toggle hides; the archive link remains.
- Light and dark themes follow the OS, with a manual toggle.
- English only.
- The site sells nothing directly; products link out to their own domains.
- SEO is built in: per-page share cards, JSON-LD (Person, ProfilePage, WebSite, Blog), canonical URLs, a sitemap and open crawling.
- Homepage terminology: **Projects** (the products), **Writing** (essays), **Background** (career) and **Reach me** (contact). The hero lessons are labelled **Building**, **Selling** and **Running**.

## Brand Commitments

- Name: Malte Hedderich. Domain: hedderich.pro. Social handle: @hedderichpro.
- Self-description: "AI engineer" and "AI engineer & product builder".
- Voice: first person, plain and specific. Numbers and dates instead of adjectives. Misses are stated as plainly as wins ("misses included"). Short declarative sentences.
- LinkedIn gets the primary action and X the secondary. GitHub is a contact channel, not a follow target.
- The day job, ML Engineering Associate Manager at Accenture, is supporting credibility in Background, not the headline.
- [DESIGN.md](DESIGN.md) (the Electric Press system) is the incumbent visual authority.

## Evidence on Hand

- Portrait: `src/lib/assets/malte-hedderich.png` (1250 × 1250).
- Four live products with dated first commits and launches, listed in `src/routes/+page.svelte`:
  - **Emblemry** (emblemry.com): first commit 2026-08-02, launched 2026-08-10.
  - **Stamp Stat** (stampstat.com, iPhone): 2026-07-26, launched 2026-09-14.
  - **Genhone** (genhone.com): 2026-01-11, launched 2026-04-21.
  - **Genwriter** (genwriter.com): 2023-11-16, launched 2024-08-14.
- Three lessons with real detail, shown in the hero:
  - a ChatGPT plugin is mostly an MCP server with OAuth in front of it;
  - 49,251 Shorts ad impressions in a week, with an average play of 1 second;
  - Emblemry's sign-in returned a 404 for 20 days, 10 of them with Google Ads running.
- Five long-form posts, October 2023 to February 2026, in `src/lib/content/blog/published/`.
- Career facts:
  - Accenture: current role.
  - Serviceware: two years; shipped intent recognition, semantic search and a production LLM app in 2023.
  - TU Darmstadt: Business Informatics, with a thesis on open-source MLOps.
  - Tongji University, Shanghai: a year of Software Engineering.
- Channels: LinkedIn `/in/hedderich`, X `@hedderichpro`, GitHub `maltehedderich`, and the encrypted email.
- **Absent, do not invent:** testimonials, follower counts, user or customer numbers, revenue, customer logos, press mentions, and any product status beyond "live".

## Product Principles

1. **Evidence before claims.** Dates, numbers and live links carry the credibility.
2. **Misses count as lessons.** A failure stated plainly is part of the proof.
3. **Everything leads to a follow.** Following on LinkedIn, then X, is the main action. Product links and contact come after it.
4. **Social is the feed; the site is the record.** Short lessons live on LinkedIn and X. The site holds the work, the long-form writing and the background behind them.
5. **Static and durable.** Pages ship as prerendered files and keep working without JavaScript wherever they can.

## Accessibility & Inclusion

No formal conformance target has been set. The current build already has a skip link, visible focus rings, hit areas of about 44px, reduced-motion handling, fallbacks for visitors without JavaScript, and an OS-aware theme. New work should keep at least that standard.

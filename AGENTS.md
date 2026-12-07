# Repository Guide

## Scope

Maintain Gerui Lv’s personal academic website at
[greenlv.github.io](https://greenlv.github.io/). Make changes for this site
and its GitHub Pages deployment. Treat the inherited Jekyll theme as local
site infrastructure and retain its license and attribution notices.

Keep changes incremental. Preserve unrelated edits and the existing
academic presentation. Use `apply_patch` for hand edits. Keep temporary
files, private source materials, chat references, and machine-specific
paths out of the public repository. Edit the sources and let Jekyll rebuild
`_site/`.

## Content sources

| Area | Source |
| --- | --- |
| Homepage and Selected Publications | `_pages/about.md` |
| Recent News | `_data/news.yml` |
| Full publication list | `_pages/publications.md` |
| CV and its section links | `_pages/cv.md` |
| English blog index and posts | `_pages/blogs.md` and `_posts/` |
| Site identity, URL, timezone, and build configuration | `_config.yml` |
| Top navigation | `_data/navigation.yml` |
| Typography, colors, and site styles | `_sass/_variables.scss` and `assets/css/main.scss` |
| Footer and build date | `_includes/footer.html` |
| Downloadable materials and blog images | `files/` and `images/blogs/` |

## Homepage and publications

- Use the owner’s canonical titles, `Special Research Assistant
  (Postdoctoral Researcher)` and `特别研究助理（博士后）`. Keep the biography
  free of recruitment and admission language.
- Keep the homepage section order: About Me and Research Interest, Recent
  News, Research Scope of NASG, Open-source projects, Selected Publications,
  and Technical Impacts. Keep NASG prominent. Put detailed education,
  honors, patents, alumni, talks, internships, teaching, and academic
  service on the CV.
- Use quoted `YYYY-MM` values in `_data/news.yml`. The homepage sorts by
  date and shows the newest entries up to the limit in `_pages/about.md`.
  News `content` is rendered as HTML, so add only trusted site content.
  Keep news items concise and match the CV facts when both pages cover the
  same event.
- Maintain the homepage’s uncategorized Selected Publications by hand.
  Maintain the full, grouped Publications page separately.
  Preserve wording, author order, venues, metrics, links, and existing
  grouping unless the requested edit changes them.
- Keep navigation limited to the site title as Home and the standalone
  Publications, CV, and Blogs pages. Use trailing-slash page routes.

## CV

- Keep Honors and Awards before the separate Patents and Standards &
  Drafts sections. Match the adjacent entries’ format. Use the supplied
  official names, dates, and results for awards. Keep the public CV award
  year and the month-based news date in their respective formats.
- For patents, verify the formal title and inventor order from the supplied
  records or owner confirmation. Put inventors on the next line and
  emphasize **吕格瑞**. Use a verified publication number when available and
  link a title only to a matching, working public record. A confirmed public
  number may stand alone. Use the existing granted format for confirmed
  grants. Leave application numbers, application or publication dates, and
  interim status labels out of the CV unless requested.
- Use the issuing body’s title, author order, and record link for standards
  and drafts. Label drafts as drafts and keep the section open to records
  from different organizations.
- Keep Academic Service in two groups, Journal Reviewing and Conference
  Service, with plain-text list entries. List CCF-ranked journals from A
  through C first, then the remaining ranked journals by JCR Q1 through Q4.
  Put unranked journal entries after the ranked journals unless the owner
  specifies a position. Use verified rankings and concise conference roles
  in the existing style.
- When renaming or splitting a CV section, update its heading ID, the
  visible label and link in the CV contents, and any other in-repository
  references together. Test the rendered jump and the direct fragment URL.

## Presentation

- Keep the existing sidebar and restrained academic layout. Use Royal Blue
  `#4169E1` for links and accents, `#274FC7` for link hover, Georgia for
  headings and names, and system sans-serif for body text and controls.
  Keep base text at 16px on small screens and 17px from the medium breakpoint.
- Keep the news panel understated and publication tags secondary to titles.
  Match the homepage’s compact title-and-venue format for Selected
  Publications. Use explicit `<br>` elements where entries need line
  breaks inside a `markdown="1"` container. Add `markdown="1"` where
  nested HTML must contain rendered Markdown.
- Keep the NASG and CV alumni tables scrollable inside their own containers
  on narrow screens. Preserve the current-page navigation indicator,
  mobile menu, and visible keyboard focus.

## English blogs

- Work from the author’s Chinese article and the relevant project
  documentation. Preserve the argument order, commands, version-sensitive
  facts, platform scope, and limits. For later factual revisions, edit the
  affected passages. Prefer version-neutral wording for ongoing behavior
  and keep exact versions where they affect the instructions or claims.
- Use `_posts/`, category `blogs`, and an explicit trailing-slash permalink
  under `/blogs/`. Include `excerpt`, `header.teaser`, `header.teaser_alt`,
  and the canonical Chinese article URL in `chinese_url`. Prefer English
  project docs in English posts, verify links, and remove source-platform
  markup. Keep comments, related posts, old sharing controls, and
  reading-time labels disabled unless requested.
- Place published images in `images/blogs/`. Use English 16:9 WebP covers,
  normally 1280×720 when the source supports it. Target under 200 KB and
  keep covers under 300 KB unless there is a documented visual reason.
  Inspect generated text at full size, regenerate malformed text, and
  compare the optimized image against the original. Use specific English
  alt text and commit only the assets used by the site.
- Keep layout changes in the existing `.blog-*` styles. Check the index and
  affected posts on desktop and at roughly 390px. Verify cover and text
  alignment, action-link legibility, and code-block overflow. Before
  publishing, compare the English post with its source and check for stale
  documentation links or image references.

## Build and check

Use the [README](README.md#preview-locally) to set up the locked bundle and
start the loopback preview. Reuse `vendor/bundle/` across sessions. Keep
Bundler configuration, dependency caches, and generated output out of Git.
GitHub metadata warnings about a missing token or rate limit are non-fatal
when the Jekyll build completes successfully.

1. Run `git diff --check` and `bundle exec jekyll build`.
2. For page and style changes, verify `/`, `/publications/`, `/cv/`,
   `/blogs/`, each changed blog route, and `/404.html`.
3. Check desktop and a roughly 390px-wide mobile viewport. Verify that the
   page has no horizontal overflow, the mobile menu opens, and the NASG
   and CV alumni tables scroll within their own containers. Check any
   affected CV fragments and exercise the relevant interactions.
4. For moves, compare the source text before and after. For new downloads,
   verify the rendered link and compare the file with the supplied original.
5. When a push is requested, use this repository’s `origin/master` and
   review the outgoing diff. When live verification is requested, check the
   Pages deployment and read back the affected public pages or assets.

The footer’s year and **Last updated** date come from the Jekyll build
timestamp, `site.time`. Keep rebuilds event-driven unless the owner
requests a different policy.

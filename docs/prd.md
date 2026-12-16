# Product Requirements Document: Needle & Press Records

- Repository: `w0007-vinyl-record-archive`
- Concept: Vinyl record shop and archive
- Owner: gtkrshnaaa
- Status: Implemented (v1)
- Design direction: Classic obsidian amber

## 1. Product Summary
Needle & Press is a design stock record shop and archive. It presents a searchable crate catalog, detailed record pages with tracklists and pressing notes, weekly staff charts, and a persistent want list for later digging.

## 2. Goals
- Make browsing a diverse record catalog fast and enjoyable.
- Give each record enough context to feel like a staff recommendation.
- Highlight staff taste through weekly charts.
- Keep want list state local and easy to manage.

## 3. Non-Goals
- No live marketplace pricing or external discography API.
- No audio streaming or preview player in the first build.
- No payments or shipping calculator.

## 4. Target Audience
Collectors, casual vinyl fans, and gift shoppers who value curated picks and clear pressing details.

## 5. Brand and Visual Direction
Classic obsidian amber theme with a black canvas, charcoal surfaces, amber accents, Newsreader display type, DM Sans body copy, and subtle hairline rules.

## 6. Routes and Information Architecture
| Route | Purpose |
| --- | --- |
| `index.html` | Home with hero, featured records, staff chart teaser, and visit CTA |
| `pages/records.html` | Record archive with search, genre, and decade filters |
| `pages/records/<slug>.html` | Record detail with tracklist, pressing notes, and want list action |
| `pages/charts.html` | Weekly staff charts |
| `pages/journal.html` | Listening notes and new arrival journal |
| `pages/visit.html` | Hours, location, buying notes, and listening bench details |

## 7. Content Model
- Record: title, artist, slug, genre, decade, label, pressing, condition, price, tracklist, notes, cover.
- Chart: week, staff member, ranked records, short commentary.
- Journal post: title, slug, date, category, excerpt, body, related record.

## 8. MVP Features
- Record catalog with live search and genre and decade filters.
- Record detail pages with tracklist, pressing metadata, and related records.
- Want list drawer with quantity or note fields and localStorage persistence.
- Weekly staff charts with linked records.

## 9. Future Features
- Trade-in inquiry notes.
- Label spotlight routes.
- Saved search presets.

## 10. Interaction and State
- Storage keys: `needle-press-wantlist`, `needle-press-favorites`.
- Search matches title, artist, label, and notes.
- Dialogs trap focus and restore focus on close.

## 11. Accessibility and Performance
- Semantic landmarks, skip link, visible focus rings, and aria-live status messages.
- Cover art compressed and dimensioned to avoid layout shift.
- Axe and Playwright coverage required after implementation.

## 12. Technical Constraints
- Static HTML, modular CSS, classic deferred JavaScript through `window.NeedlePressApp`.
- Works from `file://` and the unprivileged nginx container.
- Deploy scripts enforce the dynamic 50% host CPU and memory budget.

## 13. Scaffold Status
This repo contains the PRD, themed shell, placeholder routes, Docker config, and lifecycle scripts. Data, content, interactions, and tests follow later.

## 14. Implementation Status
All PRD routes, data models, interactions, Three.js item renders, automated Playwright checks, and verification evidence are implemented in v1.

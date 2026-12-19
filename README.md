# Wonjun Jeon — Personal Archive

> **Canonical design and implementation blueprint.** This README is the single source of truth for the website's purpose, content hierarchy, visual system, page behavior, content model, privacy rules, build process, and future maintenance. A future developer (or a future ChatGPT session) should be able to understand the project from this file without reconstructing decisions from earlier conversations.

**Blueprint prepared:** 3 December 2026.

**Project status:** First working static preview + Sanity schema scaffold. The preview runs with demonstration content. It is **not yet connected to your Sanity project or your GitHub repository settings**. The website must not be published from demo mode.

---

## 0. Non-negotiable source and editorial rules

These rules take precedence over convenience or design preferences.

1. **Do not rewrite the owner's supplied wording.** When content supplied by Wonjun is added to the website, preserve its spelling, punctuation, capitalization, wording, sentence structure, and unfinished form exactly as provided. Do not silently proofread, paraphrase, summarize, or improve the writing. This includes literal placeholders such as `TBD` and `Need refinement` in the private source material.
2. **Orange instructions are author-only.** Never copy orange instructions from the PDF/Figma notes into public body fields. Temporary reminders may be kept in Sanity's `editorNotes` field while the Sanity document remains an unpublished draft; the schema requires that field to be cleared before the document can be published. The website build never requests or renders it. Keep any long-term/private instruction archive in a separate private source.
3. **Draft placeholders must never appear in the public build.** Records containing `TBD`, `<Short description>`, `Need refinement`, `Will be uploaded later`, `~~~`, or `[INTERNAL NOTE]` are held back by the build script. Each Sanity document also has a `Publish on the website` switch which is OFF by default, but that switch only controls this website's build; it is not a Sanity data-access permission. Keep unfinished records as Sanity drafts until ready. Do not publish unfinished content just to make the page look populated.
4. **Do not invent details.** Never invent exact days when only a month or year is known; never invent photo capture dates, project dates, roles, outcomes, or descriptions. The content model supports month/year labels and year-only data.
5. **Content must adapt to its length.** Cards and narrative sections use natural document flow. Do not set fixed heights for text areas or truncate content merely to preserve a mockup's dimensions.
6. **The design follows the story, not the other way around.** Keep the owner's natural writing style. Layouts should expand for long writing, many photographs, and additional events.
7. **Do not publish the source PDF itself.** The 15-page source document contains private instructions, unfinished writing, and reference-only material. Its approved visual references are copied into `docs/design-reference/`; the full source PDF should remain private unless the owner explicitly asks otherwise.

### Demo mode versus real published content

- `content/demo-content.json` is demonstration content used to render the website before Sanity is configured.
- A visible preview notice appears on internal pages in demo mode. The homepage intentionally stays clean and contains only the agreed homepage elements.
- Some demo descriptions are explanatory sample copy, not the owner's final wording.
- The GitHub Actions workflow sets `REQUIRE_SANITY=1`. It will fail rather than publish demo content if `SANITY_PROJECT_ID` has not been configured.
- Do not treat the demo JSON as the definitive source of the owner's stories. The approved source text remains the owner's source document and later Sanity entries.

---

## 1. Project purpose and identity

### 1.1 What this website is

A personal archive and storybook documenting:

- how the owner grew up;
- experiences and turning points that helped shape him;
- projects, initiatives, leadership, and other work;
- thoughts, memories, book reviews, and essays;
- photographs connected to the original stories and projects.

It is not intended to be a conventional online résumé. It should introduce Wonjun to friends, colleagues, and new acquaintances, invite people to explore, and make it easy to connect or discover possible collaborations.

### 1.2 Qualities to communicate

- Simple
- Friendly
- Professional
- Sincere

The overall tone should be warm and approachable without becoming childish, corporate, or overly decorative. The site should feel like a thoughtfully curated personal library or a personal book with an editorial layout.

### 1.3 Reference websites

- [Nicole J. Kim](https://www.nicole-jkim.com/) — approachable introduction, visual personal storytelling, and a clear distinction between who someone is and what they have done.
- [Gates Notes](https://www.gatesnotes.com/) — an organized archive of essays, books, ideas, and work.
- [Stanford University](https://www.stanford.edu/) — editorial storytelling, optimism, and confident use of content hierarchy. Borrow the clarity and editorial rhythm, not institutional complexity.

The references are sources of direction, not templates to copy.

---

## 2. Sitemap and global navigation

The same sticky navigation appears on every page, in this exact order:

1. **Home**
2. **My Story**
3. **What I've Done**
4. **Essays**
5. **Album**
6. **Connect**

### Navigation behavior

- Sticky/fixed at the top while scrolling.
- Same visual treatment and ordering across all pages.
- Current section receives a restrained active indicator.
- Desktop: one horizontal row when space allows.
- Mobile: all six links remain visible, wrapping into two compact rows if needed. Do not hide the navigation behind a hamburger menu in the first version.
- Keyboard focus must be visible.

### URL routes in this implementation

The first version uses hash routes so it can run on GitHub Pages without server-side routing rules:

```text
#/home
#/my-story
#/my-story/:milestone-slug
#/my-story/interlude/:interlude-slug
#/what-ive-done
#/projects/:project-slug
#/essays
#/essays/:essay-slug
#/album
#/connect
```

The hash-route mechanism can later be replaced with clean paths if hosting and routing requirements change. Keep links generated from CMS slugs, not hard-coded page IDs.

---

## 3. Global visual system

### 3.1 Overall visual direction

- White background, not cream.
- Bright, optimistic, restrained, and editorial.
- Generous whitespace and a clear hierarchy.
- Personal-storybook elements: handwritten chapter titles, date stamps, a subtle timeline spine, small marginal notes, dotted connectors, occasional arrows, and delicate separators.
- Keep decorative elements subordinate to the writing and photographs.
- Avoid generic portfolio gradients, excessive cards, and motion that distracts from reading.

The pastel palettes supplied earlier were references for emotional tone only. They are not a requirement to reproduce those exact hex codes.

### 3.2 Current implementation palette

These are the current CSS tokens, and may be refined after the remaining page designs are approved:

| Token / purpose | Current value | Use |
|---|---:|---|
| Page background | `#FFFFFF` | All page backgrounds |
| Main text | `#262523` | Primary text and headings |
| Muted text | `#77736F` | Secondary metadata |
| Soft muted text | `#9B9690` | Footnotes and low-emphasis labels |
| Hairline | `#E9E4DF` | Delicate separators and borders |
| Strong border | `#D9D0C9` | Controls and visible card boundaries |
| Dusty blue | `#719DB5` | Timeline nodes and restrained accents |
| Deep blue | `#496E82` | Links, active navigation, and date labels |
| Soft peach | `#F1B79D` | Warm accent |
| Peach wash | `#FFF4ED` | Photo/card backgrounds |
| Pale lavender | `#ECE3F7` | Interlude and selected-project accents |
| Lavender ink | `#655578` | Text on lavender elements |
| Soft sage | `#E6EEE7` | Optional future supporting accent |

Use charcoal text on light backgrounds for readability. Accent colors should be used sparingly and consistently. Do not assign meaning to a color unless that meaning is explained in the component design.

### 3.3 Typography

Current implementation:

| Typeface | Role |
|---|---|
| **Source Serif 4** | Main page titles, milestone and project titles, essay titles, long-form editorial emphasis, quotations |
| **Source Sans 3** | Body text, navigation, dates, descriptions, labels, controls, and general interface copy |
| **Caveat** | Handwritten chapter titles and occasional short marginal notes only |

Rules:

- Source Sans 3 is the default reading face.
- Source Serif 4 provides the literary/editorial character.
- Caveat is decorative. Never use it for paragraphs, small metadata, or long descriptions.
- Body text should remain comfortably readable at desktop and mobile sizes.
- Use modest tracking for small uppercase labels; keep ordinary paragraph tracking normal.
- Use generous line-height for essays and milestone writing. A practical starting point is around 1.5–1.7 for body paragraphs and around 1.05–1.2 for display headings.
- Font-size changes in essays should be chosen from controlled options rather than arbitrary free-form styling.

The owner intends to provide a more specific typography reference later. Treat that as an additional refinement, not a reason to replace this initial pairing without discussion.

### 3.4 Shared design principles

- Purposeful: every element has a reason to exist.
- Clear: visitors should understand where they are and what can be clicked.
- Reader-friendly: natural paragraph widths, legible text, meaningful headings.
- Distinctive: the website should feel personal, not like an off-the-shelf résumé template.
- Responsive: desktop, tablet, and mobile layouts must all work.
- Maintainable: page templates and content are separate.
- Efficient: avoid unnecessary libraries and heavy animation.

---

## 4. Home page specification

### 4.1 Contents — strictly limited

The homepage contains only:

1. Global navigation.
2. Introductory hero section.
3. Footnote/footer.

Do **not** add:

- content preview cards;
- “A little bit about my world” or equivalent content sections;
- a “Let's Connect” button;
- promotional calls to action;
- featured stories or project lists;
- newsletter prompts;
- other interactive widgets.

The only interactive controls on the homepage are the navigation links. The hero content itself is a static introduction.

### 4.2 Hero composition

- Desktop: introduction/text on the left and portrait photograph on the right.
- Mobile: stack the introduction and portrait vertically, with sufficient breathing room.
- Keep the full hero as close as practical to one viewport. Do not compress text or image to force a strict one-screen fit on short devices; legibility takes precedence.
- White background.
- Short introduction; the current wording is provisional and can be replaced in Sanity.
- Optional values line may sit within the introductory block, but it must not become a separate content section.
- No CTA button.

### 4.3 Homepage settings stored in Sanity

The single `Website settings & homepage` record controls:

- wordmark/full name;
- eyebrow/location text;
- headline;
- short introduction;
- optional values line;
- portrait and alternative text;
- footnote;
- contact links;
- language proficiency labels.

Only one active site-settings record should be maintained.

---

## 5. My Story — central content architecture

### 5.1 Hierarchy

The hierarchy is:

```text
BIG LIFE CHAPTERS
  ├── MILESTONES
  │     ├── one or several EVENTS / CORE MEMORIES
  │     └── related projects (references to What I've Done)
  ├── INTERLUDES / SMALL TURNING POINTS
  └── QUOTES / REFLECTIONS (placed between milestone cards)
```

A life chapter is a major period or environment. A milestone is a significant experience or turning point within a chapter. An event/core memory is a smaller story inside a milestone. An interlude is a smaller turning point that deserves a place in the continuous timeline but does not need to be a full milestone.

### 5.2 Manual display order is independent of dates

Every chapter, milestone, interlude, event, and project has a numeric `displayOrder` field (projects use it for stable archive sorting). The My Story timeline is ordered by `displayOrder`, **not by date**.

Recommended values:

```text
10, 20, 30, 40, 50 ...
```

This leaves room to insert a new card between existing entries:

```text
10, 15, 20, 30 ...
```

Dates remain factual date metadata and are displayed as supplied. Display order is a separate editorial choice. Overlapping dates are allowed and must not be “corrected” by the website.

### 5.3 Chapter layout

Each chapter contains:

- handwritten chapter title;
- optional year/date range, only when known;
- natural-language chapter introduction;
- subtle divider from the next chapter;
- its ordered timeline items.

Current chapters in the source plan:

- Childhood
- Seoul National University

The chapters themselves are editable and can be added, renamed, reordered, or unpublished through Sanity.

### 5.4 Timeline visual language

Use:

- a continuous, subtle vertical spine;
- small circular milestone nodes;
- small date stamps beside milestone cards;
- handwritten chapter headings;
- occasional arrows and dotted connectors;
- optional handwritten margin notes attached to milestone records, used sparingly;
- delicate dividers between chapters;
- occasional quote/reflection blocks between milestones.

The timeline must remain visually coherent when a chapter has many cards. Do not hard-code connector coordinates or depend on fixed vertical card heights.

### 5.5 Milestone timeline card

A milestone card contains:

1. date or date range (if known);
2. title (optionally a shorter `timelineTitle` distinct from the full detail-page title);
3. cover photograph;
4. short natural-language timeline introduction;
5. optional active/past roles or affiliations;
6. a small selection of the most important related projects (not the full list);
7. clear “Explore this milestone” affordance.

Do not display rigid résumé category headings such as:

- The experience
- What shaped me
- Why it matters
- What I did
- Outcome

Those ideas belong naturally in the owner's prose. The public timeline should not turn the writing into a form or checklist.

The complete card is a link to the milestone page, but selected project chips remain independently clickable and open their project pages. Do not let the card overlay block project-chip clicks.

### 5.6 Automatically adjustable layout

Text and cards expand with their contents:

- no fixed card heights;
- no fixed-height paragraph containers;
- no forced ellipses on long text;
- images preserve their aspect ratio with `object-fit: cover` where appropriate;
- grid columns may become stacked on narrow screens;
- gallery layouts add rows as needed.

The layout must accommodate an overview that grows from two lines to several paragraphs without manual CSS edits.

---

## 6. Milestone detail page

### 6.1 Purpose

The timeline is the overview. The milestone page is where a visitor can choose to explore the complete experience. It should feel like a personal editorial page, not an expanded résumé entry.

### 6.2 Layout sequence

1. `← Back to My Story` link.
2. Chapter/date metadata.
3. Full milestone title.
4. Short milestone introduction.
5. Cover photograph.
6. Optional roles/affiliations (for example, where a presidency has ended but membership continues).
7. Full milestone writing, using natural paragraphs and optional subheadings.
8. One or several events/core memories.
9. Complete related-project list, linked to the corresponding project pages in What I've Done.
10. Navigation back to My Story / onward to What I've Done.

### 6.3 Natural writing, not category forms

Do not force public-facing content into the labels “The experience”, “What shaped me”, “What I did”, “Contribution”, or “Outcome”. The owner will write naturally. The Sanity document may have structured metadata and private notes, but public page sections are driven by the actual writing and optional editorial subheadings.

### 6.4 Event and core-memory presentation

Use an editorial alternating layout on desktop:

- event title/date and narrative alongside a representative image;
- alternate image/text sides on successive entries where appropriate;
- display an optional gallery beneath the event's text;
- switch to a single-column stacked layout on mobile.

Do not display fixed category labels such as “Details”, “What I did”, “Contribution”, or “Outcome”. Put the relevant information into the prose itself. Each event may have a different amount of text and photography.

Each event is separately ordered within its parent milestone using `displayOrder`.

### 6.5 Related projects

The milestone page shows the complete set of projects related to that milestone. This is distinct from the selected one-to-three project links on the timeline card.

A project is stored once. The milestone links to the project record rather than duplicating its description. Updating the project therefore updates all places where its title or link is used.

---

## 7. Interludes — small turning points

Interludes are for smaller experiences that helped shape the owner's interests, values, or direction but do not need a full milestone page.

Examples identified as candidates in the source notes include listening to TED talks, regular English-library reading, early language-learning experiences, NEXT-WAVE Summit, and programs abroad. These examples are not automatically approved final copy; only publish the records once the owner is satisfied with their wording.

### Appearance

- visually smaller and lighter than milestone cards;
- can contain a title, date/year, short note, and optional small photograph;
- use a delicate dashed border or restrained lavender note treatment;
- align with the timeline spine but do not compete visually with milestones.

### Click behavior and deletion

Each interlude has a Sanity boolean field:

- `opensDetail = true`: clicking opens a small interlude detail view/page, even if it contains only a slightly expanded version of the summary;
- `opensDetail = false`: it becomes a fixed, non-clickable card;
- deleting the interlude document removes it from the timeline entirely;
- setting `Publish on the website = false` hides it without deleting it, allowing later restoration.

This allows the owner to test the detail view and later simplify it without rebuilding the whole website.

---

## 8. Quotes and reflections

Quotes or personal lessons can be placed between selected milestones as editorial pauses. The owner wants to add more later.

A quote record contains:

- quote text;
- author/source;
- optional role/organization;
- the milestone after which it should appear;
- manual order if several quotes appear at the same point;
- publication switch and temporary author notes (draft-only).

Initial quote supplied in the source PDF:

> “Lasting impact is built on timeless values, driven by purpose, and amplified through authenticity”  
> — Yunji Chung, Meta Senior Product Designer

Presentation: generous whitespace, Source Serif 4, a quiet divider or decorative mark, and a small attribution. Avoid a large colored box.

---

## 9. What I've Done — project archive

### 9.1 Purpose

A separate, more professionally oriented archive of projects, research, initiatives, leadership, and work. It must remain distinct from My Story.

### 9.2 Project index page

- Heading and short introduction.
- Year-selection buttons near the top.
- Project cards below.
- Newest or manually selected display order, as configured.
- No long unfiltered list that requires visitors to scroll through every year.

### 9.3 Dynamic year filter

The year buttons are generated from project records. Do not manually create a new button every calendar year.

- `All years` displays all published projects.
- Selecting a year filters projects active in that year.
- A project with a start year and end year appears in every year between them, inclusive.
- A project with only a year appears for that year.
- Projects without dates remain visible under `All years` but do not appear under a specific year.
- Never invent a project date to make the filter look populated.

The Sanity project record supports exact start/end dates, year-only start/end values, and optional display labels for month/year precision.

### 9.4 Project detail page

A flexible editorial template may include:

- project title;
- date/year and organization;
- short introduction;
- cover photograph;
- full natural-language project story;
- optional contribution / role information;
- optional outcomes or impact;
- gallery and supporting materials;
- related milestone links.

These are optional content opportunities, not mandatory public headings. Do not force every project into a résumé form. The user can write the account in a natural voice.

### 9.5 Example project records in the supplied content plan

- SNUTI after Silicon Valley
- SNU Coco

They are selected as related projects for the SNUTI to Silicon Valley milestone. Their actual descriptions and dates must be entered or confirmed by the owner; this blueprint does not invent them.

---

## 10. Essays — private writing workflow, public reading pages

### 10.1 Purpose

A separate archive of personal writing: ideas, book reviews, memories, reflections, and other thoughts. It should feel like a personal editorial publication, with Gates Notes as a reference for archive organization and reading experience.

Newsletter functionality is a possible future extension, but it is **not part of version 1**.

### 10.2 Authoring experience

The owner writes and edits through the private Sanity dashboard, not by editing source code. The public website only renders published essays.

The editor provides:

- draft / publish status;
- preview before publishing;
- title, slug, publication date, short excerpt;
- a choice of predefined essay layout;
- rich-text body editing;
- bold, italic, underline, links, lists, headings, quotations;
- selected highlight/accent styles;
- controlled text colors;
- controlled text sizes;
- controlled font-family options;
- cover photograph and optional embedded images;
- image alternative text and captions for editorial images.

The first editor version exposes a curated set of fonts (Source Sans 3 and Source Serif 4) and selected sizes/colors. It is not an unrestricted WordPress clone or arbitrary page builder. The controlled options help the essays feel individual while keeping a recognizable site-wide identity.

### 10.3 Prepared essay templates

Three templates are included:

1. **Classic Essay** — large editorial title, narrow reading column, clean paragraphs; suitable for reflections, opinions, and book reviews.
2. **Photo Essay** — stronger image presence, captions, and more visual pacing; suitable for travel and memories.
3. **Editorial / Field Notes** — more expressive title treatment, quotations, highlights, and section breaks; suitable for ideas and longer notes.

The selected template changes layout, not the underlying essay text. The editor's body formatting remains available within each template.

### 10.4 Public/private boundary

- Only the owner can sign in to the Sanity Studio and edit records.
- Visitors do not need an account to read published essays.
- Drafts and editor notes are not queried into the public build.
- A public published essay is still publicly accessible and can be copied or indexed. A private author dashboard does not make the published article private.

---

## 11. Album — central photo archive

### 11.1 Core rule: Album legend comes from the page title

The visible Album legend must be the current title of the page from which the photo came. Do not write an independent, arbitrary caption title for the Album.

A photo record has a required `sourcePage` reference. The Album fetches the referenced page's current title at build time. If the owner renames that milestone/interlude/project/essay and publishes the change, the next build displays the new title automatically.

### 11.2 Date rule

The date shown is the date the photograph was taken, never its upload date or the date the containing essay was published.

- Exact capture date: store `dateTaken`.
- Only year known: store `yearTaken` and display only that year.
- Unknown: leave the date empty until confirmed; do not invent one.

### 11.3 Photo fields

| Field | Purpose |
|---|---|
| Image | Original photograph/media asset |
| Alt text | Accessibility description; not the visible Album legend |
| Date taken | Actual capture date, if known |
| Year taken | Use when exact capture date is unknown |
| Originating page | Required reference to milestone, interlude, project, or essay |
| Include in Album | Controls whether it appears in the public Album |
| Publish on website | Controls whether the photo record is included in the public build |
| Author notes | Temporary reminders in unpublished drafts only; clear before publishing |

### 11.4 Album behavior

- Every published photo with `Include in Album = true` and a published originating page appears automatically.
- Photos with `Include in Album = false` can still be used on their original page, but do not appear in the Album.
- Clicking the image opens an accessible lightbox.
- The linked source page title and “Open original page” link take the visitor back to the content where the photo belongs.
- Display date taken (exact date or year-only) when available.
- Sort newest capture date first; photos without date metadata should not be assigned a false date.

### 11.5 Source page options

The current photo schema permits milestone, interlude, project, or essay as its originating page. Events are contained within milestone detail pages, so an event photograph should normally reference the parent milestone as its Album source. If a future event becomes an independent page, add it as a source-page type deliberately.

---

## 12. Connect page and owner information

The Connect page contains contact links, language proficiency, and the résumé download.

### Contact details supplied by the owner

| Service | Display | Destination |
|---|---|---|
| LinkedIn | linkedin.com/in/wonjunjeon | https://www.linkedin.com/in/wonjunjeon |
| Gmail | juneie24@snu.ac.kr | mailto:juneie24@snu.ac.kr |
| Instagram | @juneie24 | https://www.instagram.com/juneie24 |
| Linktree | linktr.ee/juneie24 | https://linktr.ee/juneie24 |

### Languages supplied by the owner

| Language | Proficiency |
|---|---|
| English | Full professional proficiency (ILR 4, CEFR C1) |
| French | Professional working proficiency (ILR 3, CEFR B2) |
| Korean | Native or bilingual proficiency (ILR 5, CEFR C2) |

### Résumé download

A temporary test PDF is included at:

```text
assets/documents/resume-placeholder.pdf
```

Replace it with the approved résumé PDF before launch. Do not leave the placeholder file in place when the website is presented as finished.

---

## 13. Accessibility, responsiveness, and interactions

### 13.1 Responsive rules

- Desktop: generous content width, two-column milestone/event/project layouts where appropriate.
- Tablet: reduce gaps, keep the navigation readable, and allow chapter descriptions to move below the chapter title.
- Mobile: stack photos and text, retain all navigation links, wrap project/year filters, reduce decorative line complexity, and preserve readable font sizes.
- The site must work without hover. Hover effects may be a small enhancement but cannot hide essential information.

### 13.2 Motion

- Subtle hover/focus treatment on cards and links.
- Gentle card emphasis if useful.
- Lightbox for photograph viewing.
- Respect `prefers-reduced-motion`.
- No motion required to understand timeline content.

### 13.3 Accessibility

- Semantic headings and landmarks.
- Descriptive alt text for meaningful images.
- Keyboard-visible focus states.
- Buttons for controls (e.g. year filters and lightbox), anchors for navigation.
- Sufficient contrast.
- Do not rely on color alone to communicate a state.
- Keep the lightbox close button keyboard accessible and support Escape.

---

## 14. Privacy and publishing policy

### 14.1 Private author dashboard

The Sanity Studio is the private editing environment. The author signs in with a Sanity account to create, upload, revise, preview, publish, or unpublish records. Visitors do not sign in to read public content.

### 14.2 What is and is not private

- Sanity's native unpublished draft versions are not part of the public static build.
- Orange instructions may be kept temporarily in `editorNotes` while a record remains an unpublished draft. The schema validation requires `editorNotes` to be empty before a document can be published.
- The build queries only records with `isPublished == true` (except the site settings singleton) and applies a second placeholder scan. `isPublished` is a website-build switch, **not** a security permission in Sanity.
- A published page or image copied into the static website is public. Anyone who can visit the site can potentially copy or scrape its content.
- `noindex` or “discourage search engines” is not access control.
- If the owner later requires that some published pages/photos be visible only to specifically authorized visitors, GitHub Pages static hosting alone is not sufficient. That would require authenticated hosting or a server-side access-control layer and a revised architecture.

### 14.3 Sanity datasets and media

A public Sanity dataset can be queried by anyone who knows the project/dataset identifiers. This applies to **all fields on published documents**, including fields that this website build does not request. Therefore, never leave orange instructions or confidential reminders in a published document. The schema blocks publication while `editorNotes` is non-empty, and the owner should keep unfinished records as native Sanity drafts. The custom `isPublished` field only controls whether this website includes a record; it does not prevent direct API access to a published Sanity document.

Sanity's Free plan includes public datasets only. Private datasets are a Growth-plan feature; current list price is shown on [Sanity pricing](https://www.sanity.io/pricing). A private dataset can protect document reads before the build, but **once content is copied into GitHub Pages static output, the copy is public**. Sanity dataset assets are also publicly retrievable by URL even when the dataset itself is private, so treat every uploaded photograph as potentially shareable if its URL is exposed. Do not upload images that must remain confidential; use a genuinely access-controlled file service for those. See [Sanity dataset documentation](https://www.sanity.io/docs/content-lake/datasets) and [Sanity data-safety guidance](https://www.sanity.io/docs/content-lake/keeping-your-data-safe).

Never put passwords, API secrets, confidential documents, or unpublished private photos in public content fields. Never place a Sanity token in browser JavaScript. The build token, when needed for a private dataset, belongs only in GitHub Actions secrets.

---

## 15. CMS content model (Sanity)

The Sanity schemas are in `sanity-studio/schemaTypes/`.

### 15.1 Document types

| Type | Purpose | Main fields |
|---|---|---|
| `siteSettings` | Homepage, contacts, languages, footnote | name, hero copy, portrait, contacts, languages |
| `lifeChapter` | Major life chapter | title, intro, dates/labels, ongoing state, displayOrder |
| `milestone` | Significant experience | chapter reference, full title, optional timeline title, date range/ongoing state, displayOrder, timeline intro, optional margin note, detail intro, body, cover/gallery, selected projects, roles |
| `interlude` | Small turning-point card | chapter reference, title, date label, displayOrder, summary, opensDetail, optional cover/body |
| `lifeEvent` | Event/core memory within a milestone | milestone reference, title, date label, displayOrder, body, cover, extra photo references |
| `project` | Independent What I've Done record | title/slug, dates/years, displayOrder, intro/body, cover/gallery, related milestones |
| `essay` | Independent editorial writing | title/slug, publishedAt, template, excerpt, Portable Text body, cover/gallery |
| `photo` | Central media record | image, alt, dateTaken/yearTaken, sourcePage reference, includeInAlbum |
| `quote` | Quote or personal reflection | quoteText, attribution, afterMilestone reference, displayOrder |

### 15.2 Common publication fields

Content types (except the singleton site settings record) include:

- `isPublished` — defaults to false. Only turn it on when the public-facing content is ready.
- `editorNotes` — temporary author reminders for native unpublished drafts. It is never requested by the website build, and schema validation requires it to be cleared before publishing. Do not treat it as private storage on a public dataset.
- `displayOrder` — numeric manual order, independent of date where the item belongs to the My Story sequence.

### 15.3 Date precision model

For chapters, milestones, and projects, use:

- `startDate` / `endDate` when the exact date is known;
- `startYear` / `endYear` for filtering or year-only date ranges;
- `startLabel` / `endLabel` when the public display should say something like `Oct 2018` or `Feb 2022` without inventing a day.

For events and interludes, use exact `date` where known or `dateLabel` for a month/year/year-only display string. For life chapters, milestones, and projects, use `isOngoing = true` only when the record is factually continuing; an empty end date must not automatically imply “Present”.

For photos, use `dateTaken` or `yearTaken` only.

Overlapping life experiences are valid. Do not attempt to force them into non-overlapping chapters.

### 15.4 TI:um role/affiliation treatment

TI:um has two separate records inside the milestone's `rolesAndAffiliations` array:

1. **Founding President** — Dec 2024 to Mar 2026; `isCurrent = false`.
2. **Founding member · 1st cohort** — Dec 2024 to Present; `isCurrent = true`.

The milestone's full detail-page title can remain the owner's formal title (“Founding President of TI:um - Student Honor Society at SNUTI”). The optional `timelineTitle` field can use a neutral, continuing-affiliation label such as “TI:um — Student Honor Society at SNUTI” on the timeline card. This avoids implying that the presidency is still ongoing while preserving the full original title on the detail page.

Use `startLabel` / `endLabel` for month/year-only roles. The example data already demonstrates this distinction. The supplied PDF gives no dates for `SNUTI after Silicon Valley` or `SNU Coco`, so the demo deliberately leaves both projects undated. The project index therefore shows `All years` only until real project years are entered in Sanity; year buttons appear automatically as dated projects are added.

### 15.5 Project relationships

- Each project references its related milestones through `relatedMilestones`.
- Each milestone also has `selectedProjects` for the handful shown on the timeline card.
- The milestone detail page forms the complete related-project list from the project's milestone references plus the milestone's selected-project references, deduplicating by record ID.
- When creating a relationship, maintain the reverse link on the project and the selected timeline reference only when the project deserves to be highlighted on the main timeline.

### 15.6 Album source references

The Photo schema requires a `sourcePage` reference. The public Album caption is derived from `sourcePage->title`; there is intentionally no independent Album title/caption field. Renaming the source page and rebuilding the static site updates the visible Album title automatically.

---

## 16. File and folder architecture

```text
personal-archive-site/
├── index.html                         # Static HTML shell and global navigation
├── package.json                       # Root build/dev commands (no front-end dependencies)
├── .env.example                       # Sanity build environment variables (copy to .env)
├── .gitignore
├── assets/
│   ├── css/site.css                   # Design tokens, layouts, responsive styling
│   ├── js/app.js                      # Routing, rendering, year filters, lightbox
│   ├── images/
│   │   ├── profile-placeholder.svg
│   │   └── photo-placeholder.svg
│   └── documents/resume-placeholder.pdf
├── content/demo-content.json          # Design preview only; not production content
├── scripts/
│   ├── build.mjs                      # Fetch Sanity content or use demo preview, then create dist/
│   └── dev-server.mjs                 # Minimal local static preview server
├── sanity-studio/
│   ├── package.json
│   ├── .env.example
│   ├── sanity.config.ts
│   ├── sanity.cli.ts
│   └── schemaTypes/                   # Sanity document schemas
├── .github/workflows/publish.yml      # Build after code push or Sanity publish webhook
└── docs/design-reference/
    ├── my-story-first-draft.png       # Owner's annotated Figma export
    ├── event-layout-reference.png    # Selected visual reference crop from PDF page 6
    ├── home-preview.png
    ├── my-story-preview.png
    ├── milestone-detail-preview.png
    ├── projects-preview.png
    ├── album-preview.png
    └── connect-preview.png
```

`dist/` is generated by the build script and is ignored by Git. GitHub Actions publishes the contents of `dist/` to the `gh-pages` branch.

---

## 17. Design references and preview captures

### 17.1 Owner's annotated My Story design

This is the initial Figma PNG export supplied by the owner. The orange note and arrows are design instructions, not website copy.

![Owner's annotated My Story Figma draft](docs/design-reference/my-story-first-draft.png)

### 17.2 Event/memory visual reference from the PDF

A selected crop of the exhibition-style alternating text/image layout in the supplied milestone PDF (page 6). This is a visual reference only; it is not a content template to copy verbatim.

![Alternating editorial event layout reference](docs/design-reference/event-layout-reference.png)

### 17.3 Current generated page previews

The following screenshots show the current implementation and are design previews, not final user photography or final copy.

#### Home

![Homepage preview](docs/design-reference/home-preview.png)

#### My Story timeline

![My Story preview](docs/design-reference/my-story-preview.png)

#### Milestone detail

![Milestone detail preview](docs/design-reference/milestone-detail-preview.png)

#### Interlude detail

![Interlude detail preview](docs/design-reference/interlude-detail-preview.png)

#### What I've Done

![Projects preview](docs/design-reference/projects-preview.png)

#### Project detail

![Project detail preview](docs/design-reference/project-detail-preview.png)

#### Essays

![Essays preview](docs/design-reference/essays-preview.png)

#### Album

![Album preview](docs/design-reference/album-preview.png)

#### Connect

![Connect preview](docs/design-reference/connect-preview.png)

#### My Story on mobile

![My Story mobile preview](docs/design-reference/my-story-mobile-preview.png)

These reference images are stored locally with the project so the design decisions can be revisited without searching old chat messages.

---

## 18. How to run the website

### 18.1 Requirements

- Node.js 22.12 or newer for local preview (the static build was tested with Node 22.16). The GitHub Actions workflow uses Node.js 26, which is the current Active LTS line as of this blueprint's preparation date. [Node.js release schedule](https://github.com/nodejs/Release#release-schedule).
- npm.
- A modern browser.
- A GitHub repository for source code and GitHub Pages.
- A Sanity project when ready to connect the CMS.

The root static front end has no installed runtime dependencies. It uses browser-native HTML/CSS/JavaScript and Node's built-in `fetch` for the build script.

### 18.2 Preview using demonstration data

From a terminal in the project root:

```bash
npm run build
npm run preview
```

Open the local address printed by the server (normally `http://localhost:4173`). The generated content will come from `content/demo-content.json`.

To build and serve in one step:

```bash
npm run dev
```

The homepage intentionally does not display the demo notice so that its agreed minimal layout can be inspected. Other sections show a preview notice while demo content is loaded.

### 18.3 Editing through vscode.dev

The owner previously confirmed that the working environment is **vscode.dev in a browser on Windows**, with the personal website GitHub repository already open.

- Files can be edited in vscode.dev.
- Save changes in the editor, then use Source Control to commit and push to GitHub.
- vscode.dev is a code editor, not a local Node terminal. It does not itself execute the build or Sanity Studio.
- GitHub Actions can execute the build in the cloud after a commit.
- For a local interactive preview without installing tools, use GitHub Codespaces (where a terminal is available) or another Node-enabled environment.

Do not tell the owner that saving in vscode.dev automatically publishes a site. A commit/push and a successful GitHub Actions workflow are separate steps.

---

## 19. Connecting Sanity Studio

The Sanity Studio scaffold is included, but it is not yet connected to the owner's actual Sanity project.

### 19.1 Create/configure the Sanity project

1. Create a Sanity account/project.
2. Create or choose a dataset (usually `production`).
3. Record the project ID and dataset name.
4. In `sanity-studio/`, copy `.env.example` to `.env`.
5. Set:

```dotenv
SANITY_STUDIO_PROJECT_ID=your-project-id
SANITY_STUDIO_DATASET=production
```

6. Install and run Studio:

```bash
cd sanity-studio
npm install
npm run dev
```

7. Sign in with the Sanity account that should be authorized to edit the site.

The Studio may be deployed to Sanity hosting using `npm run deploy` after the project ID and dataset are configured. Keep the Studio's access controlled by Sanity authentication; never embed admin tokens into the website.

### 19.2 Authoring workflow

For every content record:

1. Create the record in Studio and keep it as a native Sanity draft while unfinished.
2. Enter its title, slug, dates/year labels, and manual display order.
3. Add the writing and photo references.
4. If needed, place temporary reminders in `Author notes` while the record remains an unpublished draft. Clear this field before publishing; schema validation blocks publication while it contains text.
5. Check the public-facing fields for placeholders (`TBD`, `Need refinement`, etc.).
6. Set `Publish on the website` to ON only when the content is approved, then use Sanity's Publish action.

The starter currently includes a static demonstration preview. A live preview that reads unpublished Sanity drafts inside the website is not yet connected; it can be added with Sanity Presentation/Preview tooling after the project is connected. Do not assume that the demonstration preview is showing your live draft content.

Unpublishing: turn the record's `Publish on the website` switch OFF and publish the change. The next static build will remove it from the public site.

Deleting: delete the record in Studio when it should no longer exist. Prefer unpublishing if the owner may want to restore it later.

### 19.3 Image authoring rules

- Upload original photos to Sanity.
- Create a Photo record for each image that needs date metadata or Album inclusion.
- Enter the actual photo capture date or year; do not use upload date.
- Select the source page.
- Set Include in Album ON/OFF.
- Reference the Photo record from the milestone, event, project, interlude, or essay where it appears.
- The Album title is derived from the selected source page's title. Photo records may link to a milestone, interlude, project, or essay. Event photographs are associated with their parent milestone page because events are sections within that page, not separate pages.

### 19.4 Editor preview and allowed origins

If using a hosted Sanity Studio or a browser preview integration, add the exact Studio/frontend origin to the Sanity project's allowed CORS origins as required. Do not use a permissive wildcard with credentials. The public site in this build is generated server-side in GitHub Actions; it does not need a browser-side Sanity write token.

---

## 20. GitHub build and publishing workflow

### 20.1 Intended architecture

The workflow is pinned to `actions/checkout@v7`, `actions/setup-node@v7` with Node.js 26, and `peaceiris/actions-gh-pages@v4.1.0` (versions checked when this blueprint was prepared). Node 26 is Active LTS at this date; the local preview build was also tested on Node 22.16.

```text
PRIVATE AUTHORING
Sanity Studio (owner signs in)
        │
        │ publish approved content
        ▼
SANITY CONTENT DATASET
        │
        │ Sanity publish webhook
        ▼
GITHUB REPOSITORY DISPATCH
        │
        │ GitHub Actions runs Node build
        ▼
STATIC BUILD (dist/)
        │
        │ publish generated files
        ▼
GITHUB PAGES (gh-pages branch, root)
        │
        ▼
PUBLIC WEBSITE
```

- Sanity is the content source of truth.
- The `main` branch is the source-code repository.
- GitHub Actions builds the static website from published Sanity records.
- `gh-pages` contains the latest generated static website, including `content.json`.
- Images remain hosted in Sanity's asset CDN and are referenced by the built website unless a future requirement changes this.

### 20.2 GitHub repository variables and secrets

In GitHub repository Settings → Secrets and variables → Actions, configure:

**Repository variables:**

```text
SANITY_PROJECT_ID     = your Sanity project ID
SANITY_DATASET        = production
SANITY_API_VERSION    = 2026-03-01 (or the API version selected for the project)
```

**Repository secret (only if needed):**

```text
SANITY_READ_TOKEN     = read token for a private dataset/build query
```

For a public dataset, leave `SANITY_READ_TOKEN` empty unless Sanity configuration specifically requires a token. A read token must never be placed in HTML, JavaScript, a public JSON file, or committed source code.

The workflow uses GitHub's automatically provided `GITHUB_TOKEN` to publish to the `gh-pages` branch.

### 20.3 Configure GitHub Pages

After a successful workflow creates `gh-pages`:

1. Open the repository's Settings → Pages.
2. Under Build and deployment, choose **Deploy from a branch**.
3. Select branch `gh-pages` and folder `/ (root)`.
4. Save.
5. Confirm that the Pages deployment completes successfully.

If the repository is `username.github.io`, it can be used as the account/user site. A repository with another name is normally served under a project path. All site asset paths in this project are relative, but confirm the final base URL after the repository is known.

### 20.4 Trigger a rebuild after Sanity publishing

The workflow listens for a GitHub `repository_dispatch` event with type `sanity-publish`.

Create a Sanity webhook that sends an authenticated POST request to:

```text
https://api.github.com/repos/OWNER/REPOSITORY/dispatches
```

Headers:

```text
Accept: application/vnd.github+json
Authorization: Bearer YOUR_FINE_GRAINED_TOKEN
X-GitHub-Api-Version: 2022-11-28
Content-Type: application/json
```

Body:

```json
{
  "event_type": "sanity-publish"
}
```

Use a fine-grained GitHub token restricted to this repository and the minimum permissions required for repository dispatch. Store it as a secret in the Sanity webhook configuration. Never put the token in the public site or in `content/demo-content.json`.

Configure the Sanity webhook to fire on the relevant published content changes. If possible, filter to the relevant document types and exclude draft documents. The build query independently filters to `isPublished == true` (plus the website settings record), and the builder checks for unfinished placeholder markers. This query filter is a site-publication rule, not a Sanity API access restriction.

### 20.5 Safe build guard

The GitHub workflow sets `REQUIRE_SANITY=1`. If `SANITY_PROJECT_ID` is missing, the build fails rather than publishing the demo JSON. This is intentional: do not accidentally deploy preview copy or placeholder images as the finished public site.

---

## 21. Maintenance and future expansion

### Frequent changes should require no code edits

The owner expects to update the site frequently during development and roughly monthly afterward. The following should be editable in Sanity:

- life chapters and introductions;
- milestones, dates, summaries, full stories, and order;
- interludes and their click/detail setting;
- events and core memories;
- quotes/reflections;
- projects and year ranges;
- essays and their layouts/formatting;
- photographs, date taken, source page, and Album inclusion;
- homepage introduction, portrait, contact links, languages, footnote.

### Future features deliberately left out of version 1

- Newsletter/subscription system.
- Private reader accounts or per-visitor permissions.
- Search across all essays/milestones/projects.
- Document archive.
- Korean-language version and language switcher.
- Full inline visual editing on the public site.

These may be added later without changing the core content hierarchy. Keep the content model normalized and page components reusable so that future page redesigns do not require rewriting or re-entering the content.

### Code maintenance principles

- CSS variables centralize palette and spacing.
- Reusable render functions keep cards and page layouts consistent.
- Sanity owns content; code owns presentation and routing.
- Avoid copying project data into milestones or photo titles into Album captions.
- Keep dates factual and display order editorial.
- Avoid extra dependencies unless a concrete requirement justifies them.
- Preserve this README as the canonical source of design and implementation decisions. Update it when the owner approves a change.

---

## 22. Quality-assurance checklist before launch

### Content integrity

- [ ] Every owner-supplied paragraph is reproduced exactly.
- [ ] Orange instructions are never placed in public body fields; temporary notes stay in native drafts and are cleared before publishing, or are kept in a separate private source.
- [ ] No `TBD`, `Need refinement`, `<Short description>`, or other unfinished markers appear publicly.
- [ ] `Posung High School` spelling remains exactly as confirmed.
- [ ] Overlapping school dates are preserved.
- [ ] Manual display order is independent of date.
- [ ] TI:um founding presidency ends March 2026; founding membership remains active to Present.
- [ ] No exact day has been invented where only a month/year is supplied.
- [ ] No photo date is inferred from upload date or event date.

### My Story

- [ ] Chapters, milestones, and interludes appear in manual order.
- [ ] Milestone cards show only concise natural prose and selected project links.
- [ ] Milestone detail pages display the full narrative and their events.
- [ ] Event cards have no forced category headings.
- [ ] Interlude click toggle works; disabling it makes the card non-clickable.
- [ ] Deleting/unpublishing an interlude removes it from public output.
- [ ] Quotes appear at the intended place.
- [ ] Related project list contains all related projects without duplicates.

### What I've Done

- [ ] Year buttons are generated from project dates/year ranges.
- [ ] Multi-year projects appear under each applicable year.
- [ ] An undated project is not assigned a made-up year.
- [ ] Each project detail page links back to its related milestone(s).

### Album

- [ ] The visible title comes from the current source-page title.
- [ ] Renaming a source page and rebuilding updates the Album legend.
- [ ] The visible date is date taken/year taken only.
- [ ] Include in Album OFF hides the photo from the Album.
- [ ] A photo links back to its source page.

### Site-wide

- [ ] Sticky six-item navigation works on desktop and mobile.
- [ ] Homepage contains only navigation, intro, portrait, and footnote.
- [ ] No homepage previews or call-to-action sections are added.
- [ ] Keyboard navigation and focus states work.
- [ ] Lightbox opens/closes and supports Escape.
- [ ] Reduced-motion preference is respected.
- [ ] No layout breaks with long text or large galleries.
- [ ] Placeholder résumé has been replaced before launch.
- [ ] Production build is Sanity-backed, not demo mode.
- [ ] GitHub Pages is publishing from `gh-pages`.
- [ ] The Sanity webhook triggers a successful rebuild after a publish.

---

## 23. Source material and decision history

This blueprint consolidates the owner's creative brief, the previous planning conversation, the annotated Figma My Story draft, and the 15-page “Milestones and experiences organized for my personal Website” PDF.

Reference files included in this repository:

- `docs/design-reference/my-story-first-draft.png` — annotated Figma export supplied by the owner.
- `docs/design-reference/event-layout-reference.png` — selected visual reference crop from page 6 of the PDF.
- generated page preview screenshots listed in Section 17.

The original PDF itself is intentionally not copied into this repository because it contains orange internal instructions, unfinished copy, and reference-only pages. Keep the original PDF separately as the content source. When the owner supplies revised content, update Sanity and this README's relevant design rules without silently altering the owner's original prose.

---

## 24. Current implementation boundary and next deployment input

This bundle provides:

- the first runnable static front end;
- demo content to inspect the layouts;
- the Sanity schema scaffold;
- the Sanity-to-static build script;
- the GitHub Actions publishing workflow;
- the canonical README blueprint and visual reference images.

It does **not** yet contain:

- the owner's Sanity project ID or dataset configuration;
- the owner's Sanity login or an already-deployed Studio;
- the actual repository owner/name or GitHub Pages URL;
- final profile photography, story photography, or final résumé;
- all final prose for every milestone, event, and project.

The next repository-specific step is to use the owner's existing GitHub repository URL so the project can be placed in the correct repository and its Pages path and Actions settings can be checked. Do not guess the repository name.

---

**End of canonical blueprint.** Keep this file with the source repository and update it whenever a design or content rule is explicitly changed by the owner.

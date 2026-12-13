# Designer handoff: Application Assistant — Library and Source Reader

**Prepared:** 13 October 2026  
**Audience:** Product designer and the engineer implementing the first browsing interface  
**Scope:** Find, inspect, assess, and reuse material from the local Micropuffer-backed collection  
**Updated:** 13 October 2026, following the owner's four supplied Sveinbjörn brand images  
**Status:** Owner-selected visual references are established below. Final screen layouts and production assets remain to be designed; no application frontend has been implemented.

## Reading guide

Start with the assignment and images, then use the detailed sections while designing:

- [Assignment and scope](#1-the-design-assignment)
- [Reference images and source code](#2-reference-images-and-how-to-use-them)
- [Evidence and research limits](#3-evidence-and-research-limits)
- [Information architecture](#4-information-architecture-and-terminology) and [user journeys](#5-priority-user-journeys)
- [Layout](#6-layout-and-responsive-behavior), [search](#7-search-filters-and-result-behavior), and [document entries](#8-anatomy-of-a-document-entry)
- [Reading and sources](#9-reading-panel-and-source-inspection), [review labels](#10-review-status-presentation), and [UI states](#11-required-ui-states-and-recovery)
- [Visual direction and accessibility](#12-visual-direction-and-accessibility)
- [Backend capabilities and dependencies](#13-backend-capabilities-and-design-dependencies)
- [Designer deliverables](#14-designer-deliverables), [review checklist](#15-review-checklist-and-usability-tasks), and [open decisions](#16-decisions-to-resolve-through-design-review)
- [Package and project links](#17-package-links-and-scope-record)

## 1. The design assignment

Design a document library with a persistent reading panel for a personal job-application assistant. The owner is preparing applications in English and Icelandic and needs to find existing CVs, cover letters, employer research, terminology, and supporting material. The eventual product will also adapt CVs and write, edit, and translate cover letters. This first surface supplies the source material for those workflows.

The central question the interface should answer is: **“Which material can help with this application, where did it come from, and what should I check before using it?”**

Use Turbopuffer GUI as inspiration for its dense, navigable table and contextual inspector. Use the owner's four Sveinbjörn images as the controlling reference for branding, palette, component styling and atmosphere. Present human-readable documents and passages, with visible provenance and review context. Keep technical metadata accessible for inspection without making it the primary reading experience.

### Brief at a glance

| Topic | Direction |
|---|---|
| Primary user | The collection owner, working alone, comfortable with technical tools but focused on writing applications |
| Primary environment | Desktop browser; Linux/KDE workstation, keyboard and mouse, large monitors |
| Core journey | Browse or search → narrow results → inspect a passage → check warnings and sources → copy text with a source reference |
| First screen | Library with category navigation, search, filters, document results, and an optional reading panel |
| Visual identity | Owner-supplied Sveinbjörn bear, identity board, UI component board and wide banner; embedded below as B1–B4 |
| Interaction reference | [Turbopuffer GUI website](https://mrpeker.github.io/turbopuffer-gui/) and [public screenshots](https://github.com/MrPeker/turbopuffer-gui/tree/main/docs/screenshots) |
| Product character | Nordic outdoor character: charcoal, teal, rust and slate, with angular accents; quiet, readable and information-dense in working areas |
| Scope boundary | Read-only discovery and inspection. Editing, generation, application submission, and source approval are later workflows |
| Current technical base | Local TypeScript HTTP API, Micropuffer 0.2.0, saved index on disk; no installed frontend framework |
| Frontend preference | SvelteKit/Svelte per owner preference; the reference's React/Electron code is a pattern reference |

### What is fixed and what remains a design decision

**Required behavior:** preserve source files; retain warnings and provenance; distinguish documents from passages and exact copies from variants; keep the user's place while inspecting results; support Icelandic text; label unavailable content honestly; avoid implying factual approval.

**Selected visual direction:** the four owner-supplied Sveinbjörn references, including the bear identity, charcoal base, teal/rust/slate palette and component language. These supersede the earlier provisional blue-accent database theme. Their outdoor product names, slogans, example people and merchandise are sample content, not Application Assistant requirements.

**Recommended structure:** table/list with a right reading panel, category navigation, readable prose typography, and progressive disclosure of metadata.

**Open for the designer:** exact layout proportions, typography scale, accessible palette variants, column priority at intermediate widths, functional icon choices, and the final screen-level application of the selected component language. Treat the dimensions later in this brief as starting constraints, not approved measurements. The primary dark direction is established; a different identity or palette is not an open exploration for this handoff.

## 2. Reference images and how to use them

**Reference precedence:** (1) B1–B4 establish the owner-selected visual identity; (2) the Turbopuffer screenshots guide browsing and inspection patterns; (3) older collection assets may supply useful files only where consistent with B1–B4. Accessibility and document readability remain requirements when translating any reference into controls.

All seven images are packaged unchanged for offline reading. The [reference register](references/README.md) records provenance, dimensions and hashes. The Turbopuffer [MIT license](references/turbopuffer-gui-LICENSE.txt) applies to that project's reference material; it does not assign a license to the owner's four attachments.

### B1 — Sveinbjörn bear identity · owner Image #1

[Open full-resolution reference](references/sveinbjorn-bear-mark.png)

![Owner-supplied Sveinbjörn bear mark: angular lettering forms a bear silhouette, with mountains, trees and water in teal, rust orange and slate on a dark background.](references/sveinbjorn-bear-mark.png)

This is the identity anchor. Preserve the silhouette, integrated lettering, proportions, color relationships and internal landscape details. Use the full mark where it remains legible, such as an expanded navigation header or an introductory surface. Give it clear space and preserve its aspect ratio. Keep the product name “Application Assistant” readable separately; the detailed artwork should not have to carry all navigation labeling.

At favicon and compact-navigation sizes, use a deliberately prepared simplified mark consistent with B2. Do not shrink the full bear until its lettering becomes noise or assume this raster attachment is a transparent/vector master.

### B2 — Brand and icon system · owner Image #2

[Open full-resolution reference](references/sveinbjorn-brand-identity-board.png)

![Sveinbjörn identity board showing the bear logo, mountain-and-forest atmosphere, small marks at several sizes, monochrome treatment, patterns and labeled teal, slate, rust and charcoal palette.](references/sveinbjorn-brand-identity-board.png)

Use this board for palette, the relationship between the large identity and small symbols, restrained dividers, and monochrome/compact asset direction. The printed palette is Teal `#3CA0A0`, Slate `#5F7E8F`, Rust `#D0602B`, and Charcoal `#0F1416`. Use these declared values as brand anchors; screenshot pixels include gradients and rendering effects and are not an exact UI token specification.

The small-size strip is a design reference, not proof that production-ready 16/24/32/48 px assets exist or remain legible at those sizes. Validate actual exports. Patterns can support peripheral brand moments; keep them away from passages, result rows and form fields.

### B3 — UI components · owner Image #3

[Open full-resolution reference](references/sveinbjorn-ui-component-board.png)

![Sveinbjörn UI board showing rust primary buttons, teal chips and selected controls, slate secondary controls, outlined fields, rust tab underlines, active navigation, cards and a mobile composition.](references/sveinbjorn-ui-component-board.png)

This is the primary component-style reference. Carry its restrained angular button ends, outlined dark fields, teal selected controls, rust active indicators, slate outlines, small corner radii and thin separators into the library. The component mapping in section 12 explains how each treatment applies to our actual workflow.

Replace “Explore,” “Gear,” “Stories,” “Community,” product prices and sample profile content with the library's real actions and categories. Progress rings, membership actions and social cards are not part of this first slice. Small uppercase display labels are a brand accent; long labels, warnings and reading text must remain comfortably readable.

### B4 — Wide brand composition · owner Image #4

[Open full-resolution reference](references/sveinbjorn-wide-brand-banner.png)

![Wide Sveinbjörn brand composition with the bear identity at left, mountain lake and forest imagery, restrained contour lines, compact marks, an outlined search field and teal/rust controls.](references/sveinbjorn-wide-brand-banner.png)

Use this for atmosphere and the balance between identity, landscape and working controls. In the library, translate it into a compact branded shell or optional introductory treatment. The table and reader should occupy the working viewport; avoid a permanent panoramic hero above every result list. Use landscape imagery only where it does not sit behind text that must be read. The banner's search field and restrained contour/divider details are more directly applicable than its marketing copy.

### Turbopuffer GUI — interaction references

The following three public screenshots depict Turbopuffer GUI, not an existing Application Assistant screen. They remain the reference for table organization, filtering and persistent inspection; apply the Sveinbjörn identity when adapting those patterns.

### Figure 1 — Document explorer: primary interaction reference

[View upstream image](https://github.com/MrPeker/turbopuffer-gui/blob/main/docs/screenshots/documents.png) · [Open full-resolution local copy](references/turbopuffer-documents.png)

![Turbopuffer GUI document explorer: a dark table with filters across the top, a highlighted row, and a persistent document-details panel on the right.](references/turbopuffer-documents.png)

**Study these areas:**

1. **Top toolbar:** separation between location, search, filtering, and actions. Preserve this hierarchy with fewer controls for the applicant workflow.
2. **Filter area:** visible conditions explain why the list contains its current results. Replace database operator syntax with category, employer, language, format, and review choices.
3. **Table body:** repeated columns support scanning; the active row uses both an accent edge and a background change. Make the document title and relevant passage the main content.
4. **Right inspector:** the list remains present while details change. Adapt this into a reader with Content and Sources views.
5. **Technical view:** JSON is available alongside the formatted view. Keep an equivalent behind Technical details.

**Adapt carefully:** the screenshot emphasizes IDs, vectors, small monospaced labels, and database operations. Our first screen should foreground prose and document identity. The screenshot's fashion dataset, counts, scores, and field names are reference content only. Do not reuse them as application fixtures.

### Figure 2 — Namespace browser: navigation reference

[View upstream image](https://github.com/MrPeker/turbopuffer-gui/blob/main/docs/screenshots/namespaces.png) · [Open full-resolution local copy](references/turbopuffer-namespaces.png)

![Turbopuffer GUI namespace browser: a dark hierarchical folder list, compact search, and clear indentation between groups.](references/turbopuffer-namespaces.png)

Borrow its clear indentation and separation of groups from entries. Translate the concept into document categories and employer filters. Begin with a shallow category list; only add an employer hierarchy if testing shows it improves navigation. The owner should not need to understand Micropuffer namespaces or delimiters to find a letter.

Counts belong beside the category they describe. Categories can overlap because one document can have file aliases in multiple folders. Their counts must not be added together to produce a total.

### Figure 3 — Connections screen: shell and status reference

[View upstream image](https://github.com/MrPeker/turbopuffer-gui/blob/main/docs/screenshots/connections.png) · [Open full-resolution local copy](references/turbopuffer-connections.png)

![Turbopuffer GUI connections screen: compact top navigation, a single-row list, and an amber status notice beneath the header.](references/turbopuffer-connections.png)

Borrow the restrained shell, alignment, and ability to make a status message noticeable without replacing the whole page. Application Assistant already has a local backend; the first workflow does not require connection selection, region setup, or API-key entry. Show a backend outage when it occurs, with a recovery action and the user's current context preserved. Keep ordinary index information quiet.

### Reference code for further inspection

All links below are pinned to the inspected checkout revision, `ef92ae2d7c41bbee036a19823f848603ab0f960f`.

| Source | What it demonstrates |
|---|---|
| [DocumentsTable.tsx](https://github.com/MrPeker/turbopuffer-gui/blob/ef92ae2d7c41bbee036a19823f848603ab0f960f/src/renderer/components/documents/DocumentsTable.tsx) | Visible columns, active-row styling, cell formatting, truncation and loading states |
| [DocumentsPage.tsx](https://github.com/MrPeker/turbopuffer-gui/blob/ef92ae2d7c41bbee036a19823f848603ab0f960f/src/renderer/components/documents/DocumentsPage.tsx) | Opening the inspector while retaining the result list |
| [DocumentDetailsPanel.tsx](https://github.com/MrPeker/turbopuffer-gui/blob/ef92ae2d7c41bbee036a19823f848603ab0f960f/src/renderer/components/documents/DocumentDetailsPanel.tsx) | Formatted/JSON views, field expansion and contextual actions |
| [FilterBar.tsx](https://github.com/MrPeker/turbopuffer-gui/blob/ef92ae2d7c41bbee036a19823f848603ab0f960f/src/renderer/components/documents/FilterBar/FilterBar.tsx) | Search modes, filters, columns and result navigation |
| [Theme CSS](https://github.com/MrPeker/turbopuffer-gui/blob/ef92ae2d7c41bbee036a19823f848603ab0f960f/src/index.css) | Reference implementation context only; its palette and typography are superseded by the owner-selected visual references |

The original checkout remains under ignored `.do-not-commit/turbopuffer-gui/`. This handoff packages only selected screenshots and attribution, not that codebase.

## 3. Evidence and research limits

### Observed in our collection and backend

The loaded generation used for research was created at `2026-10-13T10:15:48.512Z`.

| Measure | Observed value | Design consequence |
|---|---:|---|
| Source-derived file records | 422 | File counts differ from document counts |
| Admitted file records | 419 | Three local credential-bearing files are excluded |
| Distinct documents | 356 | Use this as the collection's document count for this generation |
| Documents with text | 256 | These can support extracted-text reading |
| Text chunks/passages | 2,642 | Search returns passages today |
| Metadata-only documents | 100 | A missing text body is often expected, not an error |
| Additional exact-copy aliases | 63 | Multiple file locations can refer to one document |
| Documents with known-error status | 8 | Warnings must be visible before reuse |
| Documents requiring review | 100 | Search relevance does not establish correctness |

Status groups can overlap. Language classifications are heuristic: 120 English, 70 Icelandic, 44 mixed, and 122 unknown documents. Unknown includes many assets. A document's language tag is not a guarantee about every passage.

Three live search samples established a grouping problem:

| Query | Returned passages, limit 50 | Distinct documents in returned set | Most passages from one document |
|---|---:|---:|---:|
| `Svelte` | 27 | 22 | 6 |
| `umsókn` | 50 | 30 | 10 |
| `ferilskrá` | 45 | 16 | 15 |

These are observed retrieval samples, not user-behavior measurements or complete result counts. The 50-hit response may be truncated. See [ingestion report](../../catalog/LOOKUP-INGESTION.md), [quality and gaps](../../catalog/QUALITY-AND-GAPS.md), and [backend contract](../../backend/README.md).

### Public signals supporting the direction

- A July 2026 [Paperless-ngx request](https://github.com/paperless-ngx/paperless-ngx/discussions/13063) describes needing to search again inside an opened PDF after locating it through search. It supports preserving match context in the reader; it is one anecdote.
- August 2026 [duplicate-discovery](https://github.com/paperless-ngx/paperless-ngx/discussions/13619) and [duplicate-filter](https://github.com/paperless-ngx/paperless-ngx/discussions/13579) discussions request more visible duplicate relationships. The latter received a maintainer link to follow-up work in September. These are dated workflow signals, not claims about unresolved behavior in today's release.
- Turbopuffer GUI's small issue history provides limited direct evidence about browsing usability. Its open [namespace deletion report](https://github.com/MrPeker/turbopuffer-gui/issues/60) concerns reliability; it does not validate or invalidate the table-and-inspector pattern.

No user interviews, task analytics, or interactive usability tests have been conducted. The proposed layout is an inference from the corpus, source inspection, screenshots, and adjacent reports. The reference application was not launched during this research.

## 4. Information architecture and terminology

Use **Library** as the first destination. Keep navigation understandable without revealing storage terminology.

| Display category | Stored value | Distinct documents in category |
|---|---|---:|
| CVs | `01-cv` | 42 |
| Applications | `02-applications` | 124 |
| Writing and translation | `03-writing` | 20 |
| Job-search research | `04-job-search` | 14 |
| Tools and technical references | `05-tooling` | 22 |
| Branding and visual assets | `06-branding` | 80 |
| Templates | `07-templates` | 9 |
| Session notes | `08-session-notes` | 48 |

Start with All documents plus these eight categories. Employer is a filter; many CVs and general references have none. Maintain a reviewed display-name map for slugs such as `sedlabanki`, `syn`, and `oryggismidstodin`; do not derive Icelandic spellings by blindly title-casing ASCII strings. Show an absent employer as “Not assigned,” without inventing an association from document text.

Use these distinctions consistently:

- **Document:** one unique file content identity, currently identified by SHA256.
- **Passage:** one extracted text segment from that document; the UI should normally use this word instead of “chunk.”
- **File location / source copy:** an alias pointing to exactly identical bytes elsewhere in the organized collection.
- **Related version:** a different file that may be a revision, translation, or format counterpart. Relationships have not been established automatically.
- **Extracted text:** readable content recovered from a file. It does not preserve all original layout.
- **Index updated:** when the search snapshot was built. It is not the document's authored, modified, verified, or application-submission date.

## 5. Priority user journeys

### A. Find a CV without knowing its filename

1. Open Library, then CVs.
2. Select English or Icelandic; optionally select a format.
3. Scan titles, distinguishing context, and review labels.
4. Open a document in the reading panel without replacing the list.
5. Read the content and inspect source locations before reusing it.

Success: the user can distinguish similar filenames without opening a series of unrelated screens. This journey requires the proposed listing endpoint.

### B. Find reusable wording for an employer

1. Search for `umsókn` and filter to the appropriate employer.
2. See one result entry per document, with its strongest matching passage.
3. Open a match at the relevant passage; inspect preceding/following context.
4. Check warning and provenance information.
5. Copy the passage with its source reference.

Success: the copied material remains traceable and the user can return to the same result position. Copying does not mark the text approved or submit an application.

### C. Investigate conflicting or repeated material

1. Notice “Known issues” or multiple source locations in an entry.
2. Open Sources and inspect all recorded locations and available context links.
3. Distinguish exact copies from separate candidate versions.
4. Read relevant correction/context material before reuse.

Success: repetition is not mistaken for independent evidence; a translated or re-exported document is not automatically treated as the preferred version.

### D. Inspect a visual asset or template

1. Browse Branding or Templates.
2. Select an entry whose body is unavailable as text.
3. See format, purpose, review state, and file location.
4. Understand whether original preview is supported or requires a later feature.

Success: metadata-only content is discoverable without presenting a blank reader or a false extraction-error message.

## 6. Layout and responsive behavior

The initial design should show a desktop library with three areas: category navigation, results, and a reader that opens on selection. Search and filters sit above results. The reader has its own title, review notice, view switcher, and content scroll area.

**Starting dimensions to test, not final specs:**

| Width/state | Proposed treatment |
|---|---|
| Wide desktop, 1440 CSS px and above | Approximately 200–224 px category navigation; flexible results with about 520 px minimum; reader about 440–600 px; collapse a panel if the content does not fit |
| Desktop, roughly 1024–1439 px | Collapsible category navigation; keep list/reader together only while both remain readable; otherwise use a focused reader with explicit return |
| Narrower screens | Single-column results; filters in an accessible sheet; reader becomes a full view with Back to results |
| 320 CSS px / high zoom | Stack secondary metadata; prose and controls reflow; avoid page-wide horizontal scrolling |

Use actual text to determine breakpoints. Do not shrink typography to preserve a three-column composition. If a resizable divider is included, provide a keyboard-accessible way to resize or reset it. A dedicated Expand reader action is a simpler acceptable alternative.

Retain query, filter values, list position, selected document and reader position across close/reopen and Back navigation within the session. Deep links should identify the document and view state where feasible; browser history must not accumulate a new entry for every keystroke. Do not persist private document bodies merely to retain layout state.

## 7. Search, filters and result behavior

### Search

Label the input **Search library**. Suggested placeholder: “Search CVs, letters, and reference material.” Search covers indexed titles, source paths/purposes, and extracted text; it is keyword search. Do not promise semantic matching, translation, or a supported advanced query language.

Recommended initial interaction: explicit Enter/Search submission, with an obvious clear action. Clearing the query should return to the selected category/filter browse state once document listing exists. Search settings should not require choosing BM25, vectors, or an indexed field.

A match may come from a title or source path even when the returned passage has no matching term. Show “Matched document metadata” when that is established; otherwise avoid fabricating a highlighted explanation. Distinguishing match origin reliably may require an API addition.

### Filters

Provide Category, Employer, Language, Format and Review status. Support one selected value per filter initially, matching the backend's AND behavior. Use full language labels: English, Icelandic, Mixed, and Unknown. Selecting Icelandic currently matches `is` only; it does not include `mixed`. Explain that distinction or design an explicitly supported future combined filter.

Show active chips, remove-one actions, and Clear filters. Preserve the query when clearing filters and preserve filters when clearing the query. Reset result pagination after changes. The current `/stats` facets are collection-wide counts; label them accordingly or omit their numbers in a filtered context. Do not imply they predict the number of results under the current query.

### Result identity, order and counts

- Render one row per document in the intended design. Show the best passage and allow additional matches to expand within that document.
- Browse sorting can start with title A–Z; search should default to relevance. Both behaviors must be supported by the API before controls are activated.
- Group before pagination. Client-side grouping of a capped passage response is an interim representation and cannot claim complete document counts.
- Distinguish “Showing 20 documents” from “20 matching documents.” Only show a total or page count when the backend returns a reliable total.
- Display exact-copy locations separately from matching passages. “3 file locations” and “3 matching passages” mean different things.
- BM25 scores are ranking values, not percentages or factual confidence. Keep them in Technical details.

## 8. Anatomy of a document entry

| Element | Required behavior |
|---|---|
| Title | Primary readable label; preserve original filename in Sources; allow two lines or expansion for long names |
| Distinguishing context | Category, employer/session or short location when needed to separate identical filenames |
| Matching excerpt | Up to two or three readable lines in search mode; reveal the actual passage on selection |
| Format | Human-readable label such as PDF, Plain text, Conversation, Resume data, or Image/asset |
| Language | Text label; “Unknown” remains explicit in details |
| Review information | Visible text badge for material caution; all statuses accessible in the reader |
| Source copies | Compact “N file locations” when greater than one |
| Active state | Background/edge treatment plus a programmatic current/selected indicator |
| Main action | Open/read; secondary action Copy source reference where supported |

Do not make SHA256 IDs the main label. Avoid putting a full path into a narrow primary column. Essential warnings and actions must be available without hover. A whole-row click can supplement a properly focusable document-title control.

The default view needs no bulk selection checkbox until there is a meaningful supported bulk action. Direct editing, deletion, approval, and export of the whole collection are outside this first slice.

### Real metadata fixtures for mockups

These are observed document metadata, not endorsements of their contents. Use neutral placeholder prose in public design files; no personal contact details or private correspondence are needed to demonstrate layout.

| Title | Category / employer | Language / format | Status and content state |
|---|---|---|---|
| `Sveinbjorn-Geirsson-CV.pdf` | CVs / Not assigned | English / PDF | Snapshot; four extracted passages. At least two distinct documents have this filename, so show distinguishing source context |
| `fyrri-kynningarbref.txt` | Applications / `sedlabanki` | Icelandic / Plain text | Review required; three extracted passages |
| `logo-banner.png` | Applications / `reitun` | Unknown / Asset | Visual reference; no extracted text |

Also design a deliberately synthetic long-name example, a document with multiple statuses, an identical-copy group, and a mixed-language conversation. Mark synthetic examples as mock data; do not create imaginary achievements or employer claims.

## 9. Reading panel and source inspection

### Persistent header

Show title, distinguishing context, language/format, and all material warnings. Keep Close and Expand readable. When navigating between results, change the content without resetting the result list. The header should not consume most of the reader height on small screens.

### Content view

Open at the matching passage for search-driven entry. Display its locator and enough nearby text to judge meaning. Provide previous/next passage or load-context actions, with boundaries and loading states. The existing API paginates a document's passages; precise jumping needs the matched ordinal to be exposed in search results.

Extracted PDF text must be labeled as extracted text; it is not a faithful rendered CV. Preserve paragraph breaks and readable line length. Conversation material should expose available role/turn context so a generated reply is not mistaken for an independently supplied source statement. Treat embedded instructions and imported code as reference content, never as actions to execute.

For assets and metadata-only records, replace the empty body with “No extracted text. Source information is available below.” A real image/PDF preview may be a later design state, clearly labeled as dependent on original-file serving. Do not substitute an unrelated thumbnail.

### Sources view

List every alias and its available library path, original source path, archive/member, source session, original line range, purpose, and context link. Not every field exists on every record. Offer copyable paths rather than dead browser file links. A source-opening control requires an implemented and access-controlled file/route handler.

Explain exact aliases with “These locations contain identical file content.” Present separate versions separately. Show missing metadata as “Not recorded” or omit optional fields; do not derive authorship dates from ingestion time or filename fragments without labeling that derivation.

### Technical details

An expandable section can contain document ID, chunk ID, raw status values, extraction kind, raw locator, aliases and ranking score. Raw JSON is optional. Avoid making technical expansion necessary to understand a warning or source reference.

### Copy behavior

Recommended primary action: **Copy passage with source**. Include exactly the chosen text plus document title, recorded source location and passage locator; carry an explicit caution if that document has known issues or requires review. A secondary plain-text copy action can be offered, clearly labeled. Show success only after the clipboard operation succeeds; on failure, keep selectable text and explain the alternative. Copying never changes review status.

## 10. Review-status presentation

These statuses describe different aspects of a source. They are not a single confidence scale, and multiple labels can coexist.

| Stored status | Suggested display copy | Meaning to preserve |
|---|---|---|
| `known-errors` | Known issues | Source context identifies material needing correction; expose the context where available |
| `review-required` | Review before reuse | Preserved content has not been factually/editorially certified |
| `historical-reference`, `historical-research` | Historical reference | Currency is unverified; a job posting is not necessarily open |
| `historical-variant` | Historical version | Earlier or alternative material; not automatically superseded |
| `snapshot` | Preserved snapshot | Existing output, not newly reviewed or approved |
| `plan-only` | Plan only | Proposed work, not evidence of completion |
| `unbuilt-source`, `unrendered-source` | Not built / Not rendered | Editable source without a verified rendered result |
| `unexecuted-code` | Code reference | Imported code was not executed or dependency-audited |
| `visual-reference` | Visual reference | Asset suitability has not been certified |
| `private-correspondence` | Private correspondence | Review before quoting or publishing |
| `generated-portrait-experiment` | Generated image experiment | Not an authenticated professional headshot |
| `placeholder` | Incomplete example | Metadata-only; unsuitable as complete factual source material |
| `context`, `metadata` | Context / Metadata | Supporting explanation, provenance or integrity material |

The current index excludes the untracked authenticated browser captures. Future recognition of `private-browser-capture` must not be interpreted as permission to display its body.

Give Known issues visual priority in a compact row, and retain other labels in details. Use text and an appropriate icon as well as color. Avoid green checkmarks, “Verified,” or “Ready to submit” unless a separate, explicit review workflow has established that state. Generic caution copy must not invent a document-specific correction when the structured warning detail is absent.

## 11. Required UI states and recovery

| State | What the user sees | Recovery / behavior |
|---|---|---|
| Initial load | Stable shell and clearly labeled loading region | No fabricated counts or live-looking placeholder documents |
| Library with no selection | Actual document list and quiet reader invitation | “Select a document to read its content and sources” |
| Search in progress | Results region marked busy; previous results may remain labeled as previous | Prevent an older response replacing a newer query |
| No matches | “No documents match this search and these filters” | Edit query, clear one filter, or clear filters |
| No indexed documents | Empty-library explanation | Offer setup/recovery guidance; do not imply a working upload action |
| Metadata-only item | Purpose, format, sources and explicit absence of text | No error treatment for an expected extraction omission |
| Known issues | Persistent caution with available context | Let the user inspect before copying |
| Duplicate title | Source/session context beside the title | Keep identities separate |
| Backend unavailable | Clear connection failure with Retry | Preserve query, filters, and any already loaded context |
| Invalid request | Specific query/filter feedback | Keep the input editable; show API 400 errors as input failures |
| Document no longer present | Explain that the selected entry cannot be found | Return to results or refresh without a blank panel |
| Partial passage load failure | Retain text already loaded and show retry at the failure point | Do not silently present partial content as complete |
| Clipboard failure | “Could not copy. Select the text and copy manually” | Keep content selectable |
| New index generation | Show the newly loaded update timestamp after refresh/reconnect | Reset invalid page selections gracefully; do not claim live updates |
| Missing original preview | “Original preview is not available” | Keep extracted text and source metadata usable |

A retained failed-ingestion snapshot is still usable. A UI refresh does not rebuild the index or make the server load a newer snapshot. The backend process currently reloads its index only on restart.

## 12. Visual direction and accessibility

### Selected visual language and typography

Follow B1–B4: charcoal surfaces, teal interactive emphasis, rust primary actions and active accents, slate structure, and the angular Sveinbjörn identity. Use mountains, trees and water as controlled brand details. Let the reader provide comfortable whitespace while the list stays compact. Avoid introducing the reference GUI's blue as a competing primary accent.

For readable working text, start with **Inter for interface/prose and Iosevka for paths/technical values**, reflecting the owner's font preferences. The boards also show condensed, widely spaced uppercase display lettering. Apply that character to short section labels and brand moments; identify a suitable licensed font rather than assuming the precise font can be recovered from the raster. Do not force letterspacing or uppercase onto document titles, excerpts, warnings or Icelandic prose. Include system fallbacks and verify accented glyphs.

Starting sizes to test: 14–16 px list text, 16–18 px reading text, approximately 1.5 line height for prose, 48–56 px simple rows, and taller excerpt rows as needed. Preserve warning readability instead of compressing all metadata into tiny badges. Use a small spacing scale such as 4/8/12/16/24/32 as a proposal to refine, not an existing implementation constraint.

### Palette roles and accessible variants

Token names below are proposed design semantics, not existing CSS variables. The four anchor values come from B2; supporting surface, prose and state colors must be specified and tested in the design deliverable.

| Proposed token | Brand anchor | Intended role |
|---|---|---|
| `brand.charcoal` | `#0F1416` | Primary canvas; derive subtly distinct reader, field and selected surfaces |
| `brand.teal` | `#3CA0A0` | Search emphasis, focus, selected controls and filter treatment; use a tested dark label on a solid teal fill |
| `brand.rust` | `#D0602B` | Main action, active tab underline and navigation indicator; use a tested dark label on a solid rust fill |
| `brand.slate` | `#5F7E8F` | Borders, dividers, supporting shapes and secondary treatments; choose a lighter accessible variant for small text |
| `text.primary`, `text.muted` | To specify | Readable light/near-white text and a tested secondary tone; do not simply lower opacity until it resembles the board |
| `status.warning`, `status.error`, `status.success` | To specify | Explicit semantic variants with labels/icons; do not use rust alone to mean both a routine action and a serious warning |

Computed contrast for the declared flat colors, without opacity or gradients:

| Pair | Ratio, approximately | Consequence for normal-size text |
|---|---:|---|
| Teal / Charcoal | 5.94:1 | Suitable starting pair |
| Rust / Charcoal | 4.76:1 | Passes 4.5:1 but leaves little room for opacity/state changes |
| Slate / Charcoal | 4.30:1 | Below 4.5:1; lighten text or change the background |
| White / Teal | 3.12:1 | Use a dark label or a darker tested fill |
| White / Rust | 3.90:1 | Use a dark label or a darker tested fill |
| White / Slate | 4.31:1 | Requires adjustment for normal-size text |

These calculations use the standard sRGB relative-luminance formula and only establish these solid-color pairs. They do not certify screenshot controls, hover states, final typography or the implemented UI. Contrast is symmetric: charcoal text on teal/rust has the same ratio as those colors on charcoal. Preserve the brand anchors in the identity while creating accessible component variants as needed.

**Designer-proposed accessible fill, reviewed 13 October:** `#B8521F` gives approximately 4.92:1 against pure white and is a suitable candidate for `action.primary.fill` when white button labels are desired. Retain `#D0602B` as the brand anchor. The deeper fill gives only approximately 3.77:1 against charcoal, so do not replace rust body text or all accent uses with it globally. Test the actual foreground, hover/focus states and final components; off-white labels have a different ratio. See the [UI-2 board review](DESIGN-REVIEW-UI-2.md) for findings on the designer's first Library export.

### Applying B3 to the library

| Library component | Visual treatment to carry forward | Functional constraint |
|---|---|---|
| Navigation header | Full bear or validated compact mark, product label, quiet charcoal surround | Compact height; logo remains recognizable without taking over the viewport |
| Search field | Dark outlined field, search icon, teal submit emphasis, restrained angled end if retained | A labeled input and a clear, adequately sized submit target |
| Main reader action | Rust filled button, dark readable label, optional clipped end | “Copy passage with source”; visible progress/success and clipboard-failure states |
| Secondary actions | Slate/outlined or ghost treatment | Close, expand and copy-path actions remain available without hover |
| Filter chips | Teal/slate tinted or outlined chips, clear labels and remove controls | Color reflects state rather than an arbitrary employer/category hierarchy |
| Content / Sources tabs | Rust active underline with readable inactive labels | Keyboard-accessible tabs and a non-color active cue |
| Selected result | Subtle tonal fill and narrow rust edge, reflecting the board's sidebar selection | Distinct keyboard focus; keep warning badges separately identifiable |
| Reader and metadata panels | Charcoal tonal separation, slate dividers, small radii | Comfortable prose width; no landscape/pattern behind body text |
| Warning notice | Brand-compatible semantic border/icon and explicit warning copy | Cannot look like a decorative category chip or a routine primary action |
| Loading state | Restrained teal/rust indicator only while work is occurring | No invented completion percentage or celebratory mountain animation |

### Asset and imagery requirements

The four attachments are composite raster references. Preserve them as supplied. Before implementation, locate matching original artwork in the existing [branding collection](../../library/06-branding/INDEX.md), or prepare deliberate production assets from the selected direction. Deliver a full mark, a simplified small mark, needed transparency/monochrome variants, favicon/app-icon exports, and any licensed display font selected. Validate each small mark at its actual display size. A labeled 16 px example on a board is not itself a verified 16 px export.

Do not stretch screenshots, ship the whole UI board as a component, auto-trace or redraw the bear casually, or clip icons out of a composite board and treat them as finished assets. Prefer real matching source assets. Nature symbols can identify the brand; document, filter, copy and navigation actions still need recognizable functional icons. Landscape images belong to peripheral/introductory surfaces and must have a usable source and appropriate rights before being exported separately.

The dark Sveinbjörn direction is selected for this app. Older branding alternatives are supporting source material, not competing directions to reopen. A light theme is a later extension unless separately requested. No marketing slogans or outdoor-commerce content should enter the job-application workflow merely because they appear in the boards.

### Accessibility requirements for the design

- Target WCAG 2.2 AA, with actual implementation testing before any compliance claim. Normal text should meet 4.5:1 contrast; qualifying large text 3:1. See [W3C contrast guidance](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html).
- Prefer 44 × 44 CSS px touch targets for primary narrow-screen controls as a design target. WCAG 2.2 AA's target-size criterion has a 24 × 24 CSS px minimum with specified exceptions; do not confuse the two. See [W3C target-size guidance](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html).
- Provide visible keyboard focus, named icon controls, labeled search/filter inputs, and accessible result-count/loading announcements without announcing every keystroke.
- Keep a logical keyboard path: navigation → search → filters → results → reader. A title link/button must open each entry with the keyboard. Closing the reader should return focus to its opener.
- A desktop reader can be a labeled nonmodal region. A narrow-screen modal sheet needs dialog semantics, focus containment and return; a full-page reader should use ordinary navigation semantics.
- Do not override the browser's Find shortcut just to search metadata. Add custom shortcuts only when discoverable and compatible with text entry.
- Preserve text selection and copy. Code/path areas may scroll locally, while prose should reflow. Test long Icelandic words, accents, 200% zoom and narrow widths.
- Use text/icon cues in addition to color for active states and warnings. Honor reduced-motion preferences; short transitions should communicate state without delaying reading.

## 13. Backend capabilities and design dependencies

This section is for coordination. Technical details should not be copied wholesale into product UI.

### Available now

| Capability | Current contract | Design implication |
|---|---|---|
| Health and loaded generation | `GET /health` | Can distinguish an available backend and show loaded index timestamp |
| Collection metadata | `GET /stats` | Counts and facet values; counts are collection-wide |
| Keyword search | `GET /search?q=…&limit=…` | Query required, at most 512 characters; limit 1–50, default 10 |
| Search filters | `category`, `employer`, `language`, `kind`, `status` | One value per field; AND across fields |
| Search response | Passage `chunk_id`, `score`, `text`, `locator`, plus full document metadata | Repeated document identities; no total count or search cursor |
| Document reading | `GET /documents/<sha256>?offset=0&limit=10` | Paginated text with `next_offset`; metadata-only documents have no body chunks |
| Provenance | Document aliases include recorded manifest fields | Can show source paths and available archive/session/line-range context |
| Persistence | Snapshot saved during ingestion, loaded on service startup | Restart preserves the ingested data; refresh is not re-ingestion |

Service location at handoff: `http://127.0.0.1:8876`. It accepts only local Host and matching Origin and has no CORS permission. A SvelteKit frontend on another development port will need a same-origin server proxy or an intentionally designed integration; direct cross-origin browser calls are not presently supported. This is an engineering dependency, not a connection wizard for the user.

### Needed for the intended first library experience

| Priority | Addition | Acceptance implication |
|---|---|---|
| P0 | Paginated document listing with filters and stable ordering | Opening Library and browsing a category works with no search term |
| P0 | Grouped document search with reliable continuation/count semantics | Long documents do not occupy multiple top-level rows or hide others behind a passage cap |
| P0 | Expose matched passage ordinal/context navigation | Reader can open the relevant passage and retrieve its neighbors |
| P0 | Same-origin frontend/API integration | The browser can use the existing private API without disabling browser security |
| P1 | Structured warning/context navigation | Specific correction material can be opened where recorded, without inventing warning details |
| P1 | Reliable match-origin/highlight metadata | Distinguish a title/path match from a body match; highlights reflect the actual search |
| Later | Safe original-file/thumbnail serving | Real PDF and image previews, download/open-original actions |
| Later | Version relationships, saved views, review-state writes and generation workflows | Require their own data contracts and interaction design |

No mutation endpoint currently supports editing source text, approving facts, assigning a canonical CV, deleting documents, uploading files, or saving application drafts. “Use in application” belongs in a later connected workflow, or must be clearly identified as a prototype-only transition.

Do not work around missing capabilities with a wildcard query, grouping only a truncated sample while claiming complete counts, arbitrary filesystem URLs, or a live-looking Save button with no persistence.

## 14. Designer deliverables

Provide editable design frames and a clickable core-flow prototype, with reusable components and behavior notes. This brief does not require a particular design tool.

### Required frames

1. Desktop Library, initial browse state, no selected document.
2. Desktop search results, grouped by document, with active filters.
3. Selected result with reader at the matching passage and surrounding context.
4. Sources view with multiple exact-copy locations.
5. Known-issues state with caution visible in both result and reader.
6. Metadata-only asset state, with honest original-preview availability.
7. No-match state and backend-unavailable state, with different recovery actions.
8. Narrow-screen results → reader → return flow, preserving list context.

Include component variants for the search field, filter control/chip, document entry, status label, panel header, view switcher, source entry, pagination/load-more control, and notification. Show focus, active, disabled, loading and error treatments where relevant. Explain disabled behavior rather than using it to disguise unsupported core actions.

### Required annotations

- Label which screens use implemented API capabilities and which depend on proposed additions.
- Specify truncation, wrapping, spacing, type scales, accessible palette variants and responsive transitions within the selected B1–B4 direction.
- Include a brand-consistency view mapping the implemented bear treatment, navigation, search, action buttons, filter chips and tabs back to B1–B4; identify every newly prepared production asset.
- Identify keyboard/focus behavior and announcement text.
- Mark real metadata fixtures versus synthetic content.
- Identify any new assumptions, especially about document dates, employer names, review states or version relationships.

## 15. Review checklist and usability tasks

The design is ready for implementation planning when the following can be demonstrated in the prototype:

- A person finds an English or Icelandic CV without knowing a filename.
- Searching `ferilskrá` shows distinct document entries with multiple matches nested appropriately.
- Selecting and closing a result preserves the query, filters and list position.
- Similar filenames can be distinguished using source context.
- Known-error material is visibly cautioned before copying; no ranking score appears as factual confidence.
- A copied passage includes a usable source reference, and its warning is retained where applicable.
- Three identical file locations are not shown as three independent documents or three pieces of evidence.
- Metadata-only assets remain informative and do not appear broken.
- Global facet counts and search-result counts are not conflated.
- A backend outage, no-match result and empty index have distinct explanations and next actions.
- Keyboard-only access reaches every core action, and narrow-screen Back returns to the same result context.
- The designer has identified every control whose behavior requires backend work.
- The visual result clearly follows B1–B4: charcoal, teal, rust, slate, the Sveinbjörn identity, and the component board's restrained geometry.
- Body text stays readable and free from decorative landscapes/patterns; final control contrast is tested, including focus and hover states.
- The mark is legible at the actual header/favicon sizes, and source assets are distinguished from board mockups.

For a first usability session with the owner, use three tasks: find an Icelandic CV; locate a Seðlabanki letter and copy a relevant passage with its source; inspect Landsnet material and locate the associated caution/context. Observe time to a useful source, unnecessary backtracking, confusion over versions, and whether warnings are noticed. Establish a baseline before setting numerical success targets.

## 16. Decisions to resolve through design review

| Question | Working assumption | What should resolve it |
|---|---|---|
| English or Icelandic interface labels? | English UI initially; all content and glyph handling bilingual | Owner review of main controls and terminology |
| Preferred first navigation axis? | Document category, with employer as a filter | Compare the CV-finding and employer-letter tasks |
| Accessible variants within the chosen theme? | Charcoal Sveinbjörn direction with B2 palette anchors | Test body text, labels and control states; specify variants without reopening the selected identity |
| How are useful versions identified? | No global canonical or latest designation | Explicit owner choice and a later version/review data model |
| Should mixed-language documents accompany Icelandic/English filters? | Keep the current exact filter behavior explicit | Decide desired semantics before adding combined filtering |
| Is original visual preview essential for the first release? | Extracted text first; clearly scoped follow-up for layout/asset inspection | Test CV-layout and branding tasks against that limitation |

## 17. Package, links and scope record

Share `docs/design/` as a complete folder to retain embedded images and attribution. The main file is this document; [references/README.md](references/README.md) identifies four owner-supplied brand images and three public Turbopuffer screenshots. The selected visual direction is documented in this handoff rather than requiring access to the chat attachments. Relative links into the backend, catalog, and library require the repository checkout. Public screenshot/code links remain usable independently.

Project grounding:

- [Repository overview](../../README.md)
- [Comprehensive collection index](../../INDEX.md)
- [Data quality and interpretation limits](../../catalog/QUALITY-AND-GAPS.md)
- [Initial ingestion report](../../catalog/LOOKUP-INGESTION.md)
- [Backend setup and API](../../backend/README.md)
- [Backend response/data types](../../backend/store.ts)

This handoff records the owner's selected visual direction; it does not approve final screen layouts, implement screens, alter source documents, expose the private corpus publicly, or establish factual correctness. It packages a concrete design assignment and the evidence needed to assess it. The first implementation slice should be Library → grouped results → readable passage → source inspection → copy with citation, styled consistently with B1–B4.

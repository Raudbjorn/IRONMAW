# Design review: Application Assistant UI-2

**Reviewed:** 13 October 2026  
**Input:** `/home/svnbjrn/Downloads/Application Assistant UI-2.pdf`, 12 pages, and the designer's accompanying delivery note  
**PDF SHA256:** `e044f5356254ec264e1a7bebe005f4af8f9c540ba32c616dcbe90330d950b143`  
**Method:** Rendered and visually inspected all 12 PDF pages; inspected extracted text for annotations; compared the proposed behavior with the current local API and saved index. No live canvas, DOM, keyboard behavior or clipboard operation was tested.

## Verdict

Keep the Sveinbjörn visual direction and the document-list/reader structure. The design carries the bear identity, charcoal surfaces, teal selection and rust actions into the actual workflow. The strongest choices are document-level grouping, visible caution labels, explicit identical-copy provenance, extracted-text labeling, and preservation of loaded content during an outage.

The next iteration should improve the working viewport, narrow-screen navigation and reader priority, then correct a small number of copy and API-contract mismatches. This is a review of the exported design, not approval of a production-ready or accessibility-verified implementation.

The [handoff](DESIGNER-HANDOFF.md) now explicitly establishes all four owner-supplied images as the visual direction, includes them in the package, and removes the earlier statement that no brand direction had been selected. The designer followed the owner's more recent direction correctly. The backend, catalog addition and design handoff remain local/uncommitted; their absence from the earlier GitHub checkout is expected.

## Page-by-page inspection

| PDF page | Visible state | Assessment |
|---|---|---|
| 1 | CV browse, no selection | Clear grouping and source disambiguation. The large header plus controls delays entry into the list, and the unused reader area has substantial empty space |
| 2 | Grouped Icelandic search | Good distinction between file locations and additional matches. Mock result counts must remain scenario data, not be described as live API totals |
| 3 | Matched passage reader | Useful highlight, context and source-aware copy action. Preserve the list; make a focused reading mode readily available |
| 4 | Sources, first part | Correct explanation that six locations contain identical bytes. Repeated full metadata cards create a very long inspector |
| 5 | Sources continuation | Confirms the long source presentation. The exported continuation is not proof of a runtime overflow bug; verify bounded panel scrolling and consider collapsed source rows |
| 6 | Landsnet known issues | Caution precedes the body and points to recorded context instead of inventing a correction. Distinguish body matches from metadata-only matches in the count label |
| 7 | Reitun asset | Useful metadata-only state and source action. Revise the assertion that an image never had extractable text and remove implementation detail from the user's explanation |
| 8 | No matches | Clear recovery choices that preserve either query or filters. The empty reader invitation adds little while there are no results to select |
| 9 | Service unavailable, retained context | Strong recovery pattern: previous results and reader survive and are identified as previously loaded. Actual retry behavior remains untested |
| 10 | Narrow search results | Content stacking is readable. The first top navigation label is clipped at the left edge; access/discoverability needs verification and revision |
| 11 | Narrow reader | Back to results is present, but it follows the full search/filter area, so reading begins far down the view. Navigation clipping remains visible |
| 12 | Component/state sheet | Good coverage of focus, failures, missing metadata and boundaries. The illustrated unknown-status 400 response does not match the current API |

## Changes requested for the next design pass

### 1. Make the narrow navigation fully discoverable — high priority

**Evidence:** pages 10 and 11 cut off the beginning of the Applications navigation item. The active Library item remains visible.

**Change:** use a compact menu, a wrapped arrangement, or deliberate horizontal navigation with an unmistakable overflow cue and complete keyboard access. Do not ship partially visible labels with no indication of how to reach the rest.

**Check:** view at real 360/390/768 CSS-pixel widths and at high zoom. Confirm all destinations can be reached and the active destination is clear. The PDF alone cannot establish whether the clipping is caused by the live layout, scrolling position, or export.

### 2. Give the reader a dedicated narrow-screen state — high priority

**Evidence:** page 11 repeats the brand header, Library title, index explanation, search field, category/filter controls and active-filter chips before Back to results and the reader.

**Change:** opening a document should foreground Back to results, document title, caution, and content. Retain search/filter state, with a compact contextual summary if useful; return to the full controls when going back. Keep technical details in an expandable section if the three-tab row cannot fit comfortably.

**Check:** the selected passage is visible promptly at a normal mobile viewport, Back restores list position and keyboard focus, and the warning remains visible before the copy action. Do not infer success from full-height board exports.

### 3. Retain the brand while offering a compact working header — medium priority

**Evidence:** the desktop frames consistently put the large bear/landscape area above search and filters. The designer reports its height as approximately 300 px; that CSS height was not independently measured from source.

**Recommendation:** keep the full composition where the owner wants it, and provide an explicit compact/reading mode for sustained Library work. A compact identity treatment should retain the bear, palette and navigation. Do not treat compact mode as permission to replace the selected branding.

**Check:** compare full and compact presentations at 1440 × 900 and 1280 × 800, with a document open. Assess visible rows, readable passage area and the amount of scrolling required to reach primary actions.

### 4. Make source locations easy to scan before expanding them — medium priority

**Evidence:** pages 4–5 show six long cards, repeating purpose, source, archive and context fields; copy actions end up far below the first entries.

**Change:** show six compact location rows with short distinguishing labels and a copy-path action. Expand a location to reveal its complete provenance. Keep every alias available; reduce repetition without discarding source evidence.

**Check:** all six locations are discoverable, long paths wrap or scroll locally, reader/header behavior stays stable, and copying a source path does not require navigating to the bottom of all cards.

### 5. Correct asset copy — medium priority

**Evidence:** page 7 says, “This is an image file, so there was never any text to extract,” and explains that original files need serving.

**Problem:** images can contain text; this extractor simply does not perform OCR. The serving explanation is an implementation detail and does not help someone choose material.

**Suggested copy:** “No text was extracted from this image. You can inspect its source details and copy its reference. Image preview is not available yet.”

If the UI knows the extraction policy, optional help can explain that OCR is not supported. Do not claim that the image itself contains no text without inspecting it.

### 6. Correct the API error fixture and coverage — medium priority

**Evidence:** page 12 uses a service error stating “unknown status value.” The current API validates filter names and basic value length, but does not reject unknown enum values.

**Observed check:** `GET /search?q=Svelte&status=some-new-status` returned HTTP 200 with an empty `results` array during this review.

**Change:** use a real 400 condition in the service-error specimen, such as an invalid limit or unknown query parameter; alternatively explicitly propose enum validation as a backend change. Keep invalid-input, no-match and outage states separate.

The designer's four main dependencies are otherwise correctly identified: listing without a search term, document-grouped search and reliable continuation/counts, matched passage ordinal, and same-origin frontend integration. Metadata-backed Sources, warning labels and asset details can use current fields; original previews cannot. Metadata-match reasons are currently inferred, not returned explicitly.

### 7. Populate the complete filter set and distinguish mock results — medium priority

**Evidence:** the designer reports only five employer options and mocked language tags/scores/passages. The current index exposes 17 folder-derived employer facet values and actual language classifications.

**Change:** populate available values from `/stats`; use a reviewed display-name map with a raw-value fallback. `general` and `gagnaforritari` demonstrate why 17 facet values should not automatically be described as 17 verified employers. Keep all options available even when polished labels are pending.

Use actual existing language classifications for API-fidelity scenarios unless the goal is explicitly to test a synthetic edge case. Label the prototype as using mock passages and result totals globally; a small “mock text” note inside the reader does not distinguish all result snippets and derived counts.

Preserve the useful long-name fixture, but do not combine it into apparent live totals without labeling the scenario. The page 6 count of three documents and one passage can be valid when two matches are metadata-only; make that distinction explicit.

## Assessment of the rust-color change

The suggested `#B8521F` fill has a contrast ratio of approximately **4.92:1 against pure white**. Original brand rust `#D0602B` gives approximately **3.90:1 against white**. The darker token is therefore a reasonable accessible action-fill variant while retaining the original rust in the brand palette.

Do not replace every rust use globally. The deeper rust against charcoal `#0F1416` is only **3.77:1**, versus **4.76:1** for the original rust against charcoal. It would be a poor automatic replacement for normal-sized accent text on the dark canvas. Specify semantic tokens such as brand rust, primary-action fill, primary-action text and warning treatment. Test the actual foreground color, not just assumed white, plus hover, focus, disabled and outlined variants.

These are computed solid-color ratios, not an audit of rendered text or every screen changed by the shared theme. The designer's reported updates to other screens could not be verified from this Library-only export.

## What to keep

- The Sveinbjörn bear, landscape treatment, charcoal/teal/rust/slate direction and restrained component geometry.
- One row per document, nested matching passages and separate file-location counts.
- Visible known-issue warnings and the clear distinction between preserved snapshots and verified facts.
- Sources copy that explains identical bytes, and the distinction between aliases and other versions.
- Extracted-text labeling and explicit absence of original preview.
- No-match recovery that lets the user retain either search or filters.
- Retaining loaded content during a backend outage.
- The proposed keyboard/focus conventions, subject to testing in the live prototype.

## Next review evidence to request

Ask the designer to render the live Library at desktop and narrow viewport sizes, then exercise search, filter removal, open/close, tab navigation, copy success/failure, load-more boundaries and retry. Record which behavior is mocked. Specifically verify that no mock action is represented as writing to the real backend.

No five sticky-note annotations were identified as separate notes in the supplied PDF; the delivery message and component sheet provide some of that information. Export those annotations with the revised boards if they contain additional assumptions or API mappings.

## Limits and artifact handling

The PDF was left unchanged. Intermediate page renders are local under `.local/design-review/ui-2/`; they are not published or added to the corpus. The main handoff and its reference register were updated to include the owner's four brand attachments and the reviewed accessible rust-fill option. Backend code, service behavior, original source files and the designer's canvas were not changed.

Unverified: live layout and scrolling, keyboard/screen-reader behavior, clipboard success/failure, navigation destinations, actual CSS token application, implementation across other screens and performance. No full accessibility-compliance claim is made.

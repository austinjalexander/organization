# Decisions

## Selected-document duplicate disposition — December 1, 2026

The user approved a one-file Downloads-to-Trash move after an identical document
was found already filed in Dropbox. Finder completed the recoverable move;
the exact item was observed in Trash and its Downloads path is absent. The
canonical Dropbox file and private working copy retain their SHA-256 hashes,
sizes, and modification times. macOS blocked command-line access to Trash,
so the trashed copy was verified in Finder rather than rehashed. No permanent
deletion, overwrite, Dropbox move, folder creation, or sharing change occurred.
Private approval, manifests, limitations, results and rollback mapping are in
`.local/catechesis-2026-12-01/`.

## Selected-book filing approved and completed — December 1, 2026

The user approved revision 1 with “approved”: one selected Downloads PDF moved
and descriptively renamed into the existing optics folder. Local SHA-256 matches
the reviewed source, the original path is absent, and all 22 pre-existing
destination entries are unchanged. Dropbox confirms the new filename, path and
size; cloud bytes were not independently hashed. The private digital holding and
physics canonical reading links are updated. The metadata-only filename index
contains 3,711 records with no errors and includes the new path. The reading stop
remains unchanged. Approval, scan evidence, results and reverse mapping are in
`.local/books-2026-12-01-photon/filing-results.json` and its manifest.

## Existing-book optics filing approved and completed — December 1, 2026

The user approved revision 1 with "approved": one exact existing Dropbox PDF
move and rename into the established optics folder, catalog reference updates,
and a metadata-only physics filename-index refresh. The file retains its provider
ID, size and client modification time. Independently retrieved post-move SHA-256
and provider content hashes match the reviewed copy; the original path is absent.
All 21 pre-existing destination entries are unchanged. No new acquisition,
folders, overwrites, merges, deletions or sharing changes occurred. The private
holding now references the canonical destination; the refreshed index has 3,695
records without errors and includes the local placeholder. Private approval,
evidence, index snapshots, results and reverse mapping are in
`.local/books-2026-12-01-grynberg/filing-results.json` and its manifest.

## One-book filing approved and completed — December 1, 2026

The user approved revision 1 of the concrete one-file proposal and its
metadata-only physics filename-index refresh. The selected PDF moved with its
filename preserved into the existing statistical physics subject folder. Local
SHA-256 and Dropbox provider content hashes match the reviewed download; the
staging source is absent. The one pre-existing immediate destination entry is
unchanged. No folders, overwrites, merges, deletion or sharing changes occurred.
The private holding now references Dropbox, and the refreshed index contains
3,694 records with no scan errors and includes the new path. Private approval,
manifests, scan evidence, verification, index snapshots and rollback mapping are
in `.local/books-2026-12-01-daily/filing-results.json` and its manifest.

## Seven-text optics filing approved and completed — November 21, 2026

The user approved revision 1 of the one-file filing proposal with "approved".
The selected PDF moved and was renamed into the existing optics folder. Local
SHA-256 and Dropbox provider content hashes match the reviewed source, which is
absent from staging. All 20 pre-existing immediate destination entries retain
their identities and metadata. No folders, overwrites, merges, deletion or sharing
changes occurred. The private catalog now references Dropbox; the approved
metadata-only physics index refresh contains 3,693 records without errors and
includes the new path. Four requested editions remain unacquired and excluded
from this filing. Private approval, manifests, index snapshots, verification and
rollback mapping are in
`.local/books-2026-11-19-optics/required-seven/filing-results.md` and its manifest.

## Confirmed user policy — October 19, 2026

- Use this repository to organize files across locations, working through Dropbox.
- Dropbox is the default home except for code, local config, and Drive-governed data.
- Local Dropbox is incomplete to conserve space; screenshots are partial cloud evidence.
- Some old material should be archived after review.
- Present plans for user sign-off before changing the files/folders.
- Use the physics repository's Dropbox organization as a reference.

## Structure approved — October 19, 2026

- D001 approved: seven-root structure, preserving `1_Studies` as the learning root.
- D002 approved: domain/context archive convention; individual archive candidates
  still require review and batch approval.
- D003 approved: review sequence and preparation of a small Desktop/Downloads pilot.

User response to the structure/review-order sign-off request: "ok, sounds good".
This is approval of planning conventions, not specific relocations or folder creation.

## B01 approved and completed — October 19, 2026

User response to the concrete ten-item B01 sign-off request: "go for it".
All ten approved moves and renames completed. Local destination SHA-256 hashes
match the original files; source paths are absent. Dropbox cloud filenames and
sizes are confirmed, independently of local verification. Cloud content hashes
were not retrieved. The physics filename catalog was refreshed; all ten new
paths are indexed. Three held source files and the older book version remain.
Private results, provider IDs, and reverse mappings are retained in `.local/`.

## Book catalog scope — October 20, 2026

- D005 confirmed: include physical books alongside digital book organization.
- D006 confirmed: add LCC as an organizational feature; retain the user's existing
  call-number labels when available and preserve their provenance.
- Catalog records may connect physical holdings, digital references, editions,
  and existing subject organization. Private item data stays in `.local/`.
- These additions authorize catalog planning and recording the supplied example.
  Shelf layouts, physical relocations, new Dropbox destinations, file moves, and
  renames remain proposals requiring their own relevant sign-off.

## Book acquisition preference — October 20, 2026

- Always check Dropbox for existing books before acquiring another copy. Use
  cloud discovery because local visibility is partial; preserve ambiguous matches
  for review. Reusable workflow and tooling are described in `BOOK_INTAKE.md`.
- Acquisition requests do not replace the existing requirement for approval of
  concrete filing or reorganization batches. Private request records, staged
  files, source evidence, and filing proposals stay in ignored `.local/`.

## BK01 approved and completed — October 20, 2026

User response to the concrete six-file book filing proposal: "approved".
All six approved moves completed into the established optics subject folder.
Local SHA-256 verification passed, Dropbox cloud names/sizes are confirmed, and
the physics filename catalog is refreshed. Cloud content hashes were not
retrieved. Five unresolved acquisition requests were excluded from this filing
approval; additional acquisitions require their own filing review. Private
approval, provenance, outcomes, and rollback mappings remain in `.local/`.

## Automatic DjVu reading copies — October 20, 2026

The user requested a skill/rule to convert DjVu files into PDFs whenever they are
encountered. Automatically convert selected accessible `.djvu`/`.djv` documents
in active organization/intake into private staging; do not ask for another
conversion confirmation. Preserve originals and OCR, reuse a verified matching
PDF when available, and prefer verified PDFs for reading. This is not a background
watcher, collection-wide hydration, source-deletion permission, or a change to
concrete-batch approval for external filing. Policy, skill, rule, and reusable
helper are linked from `DJVU_CONVERSION.md`.

## BK02 approved and completed — October 20, 2026

User response to the concrete two-file book filing proposal: "approved".
Both approved moves completed into the established optics folder. Local SHA-256
verification passed, Dropbox cloud names/sizes are confirmed, and both paths are
in the refreshed physics filename catalog. Cloud content hashes were not
retrieved. The annotated scan remains identified as such. Browser download
originals were excluded from cleanup and remain in Downloads. Private approval,
provenance, outcomes, and rollback mappings remain in `.local/`. Eight of the
eleven requested titles are now filed; three remain unacquired.

## Book security scans — October 20, 2026

The user requested security scans for new book downloads and unscanned books
selected in active work, with scan results included in the catalog. This
authorizes read-only local scans and private metadata updates without another
confirmation. Match results to exact SHA-256 values; preserve engine/signature
versions, dates, outcomes and immutable report references. No-threat results are
not safety guarantees. Incomplete scans, errors and detections remain holds.
No external uploads, automatic quarantine/deletion, background monitoring or bulk
hydration are authorized. Persistent guidance and the reusable gate are documented
in `BOOK_SECURITY.md`. The eight recently filed books were scanned locally with
updated definitions; all returned no threats detected and unchanged hashes.

## Pending organization work

- Keep the twelve remaining desktop entries on hold. Resolve data-export context
  and project, alias, app, installer and database-backup dependencies/governance.
- D004: descendant coverage and unresolved folder meanings/governance.
- Book catalog: physical location inventory, shelving zones and exceptions,
  canonical Dropbox catalog destination, and edition/label verification.

## Discovery completed — October 19, 2026

The connected Dropbox immediate-root listing exhausted pagination: 120 folders
and shared mounts plus seven files. All five clipped screenshot labels were
resolved; one shared mount is identified and held. Local metadata additionally
shows one Finder icon entry. Root enumeration is complete; descendant review
and all content/movement decisions remain pending. Private evidence is in `.local/`.

Detailed private item-level approvals and outcomes are recorded in `.local/`.

## B02 approved and completed — October 20, 2026

The user explicitly chose to assume sufficient photo-backup coverage, archive
both phone imports, and continue planning. This superseded the pending B02 hold;
it did not establish exhaustive Google Photos coverage or authorize deletion.
Three archive parent folders were created and both imports moved intact. All
610 child file IDs, names, sizes, and client modification times were preserved;
the original root locations are absent. Reverse mappings and results are in
`.local/B02-manifest.json` and `.local/B02-results.md`.

## B02b approved and completed — October 20, 2026

User response to the concrete 26-file bookmark proposal: "approved". Both specified
parent folders were created and all 26 files moved. Original file IDs, names,
sizes, client modification times, and provider content hashes are preserved;
Dropbox assigned new revision tokens and server modification times. No content
was downloaded. The other 33 immediate source entries are unchanged. Private
results and reverse mappings are in `.local/B02b-results.md` and its manifest.

## B02c approved and completed — October 20, 2026

User response to the concrete intact bookmark-folder proposal: "approved".
The folder moved intact without creating folders, renaming files, merging or
deleting. All 21 child identities, names, sizes and client modification times
match; the other 32 immediate source entries are unchanged. Dropbox changed
revision tokens. Before/after metadata is retained; content was not downloaded
or independently hashed. Results and rollback mapping are in
`.local/B02c-results.md` and its manifest.

## B02d approved and completed — October 20, 2026

User response to the concrete two-video move proposal: "approved!". Both moves
completed with original names and stable provider IDs, sizes and client
modification times. All seven existing collection entries and the held installer
are unchanged. No new folders or deletions. Contents were not downloaded or
independently hashed; old/new provider metadata is retained. Results and reverse
mappings are in `.local/B02d-results.md` and its manifest.

## B02e approved and completed — October 20, 2026

User response to the concrete three-file schedule archive proposal: "approved".
This confirms archival treatment for those exact items. The specified parent
folder was created and all three files moved with original names, stable file
IDs, sizes and client modification times. All other 29 source entries and both
existing archive entries are unchanged. No renames or deletions. Contents were
not opened or independently hashed; old/new provider metadata is retained.
Results, created-folder identity and reverse mappings are in
`.local/B02e-results.md` and its manifest.

## Visual image review — October 20, 2026

The user requested a Python helper and rule/skill so every selected image is
identified from its contents before filing sign-off, including generic filenames.
Use `tools/image_review.py`, `IMAGE_REVIEW.md` and the `review-images` skill.
Prepare private previews, actually inspect every selected image with vision
tools and bind descriptions, categories, uncertainty and frame coverage to exact
SHA-256 values. Filename/classifier guesses cannot replace visual inspection.
Selected retrieval and private previews need no further inspection confirmation;
bulk/background hydration, external classifier uploads and automatic filing are
excluded. Ambiguous or unreadable items remain holds. Classification establishes
neither inactivity, dependency freedom nor Google Photos coverage. Filing and
renaming retain their concrete-batch approval requirement.

## B02f approved and completed — October 22, 2026

User response to the concrete revision 3 image-filing proposal: "approved".
All three specified folders were created and six images moved/renamed exactly
as approved. Independent post-move SHA-256 checks and provider content hashes
match the visually reviewed originals. File IDs, sizes and client modification
times are preserved; provider revisions/server times changed and are recorded.
All other 23 immediate source entries, including the held project asset, and
three existing archive entries are unchanged. No deletions or overwrites.
Private results, created-folder identities, filing records and reverse mappings
are in `.local/B02f-results.md` and its manifest.

## B02g approved and completed — October 26, 2026

User response to the concrete revision 1 publication-reference proposal:
"approved". The specified folder was created and all three PDFs moved/renamed
exactly as approved. Independent post-move SHA-256 checks and provider content
hashes match the reviewed originals. File IDs, sizes and client modification
times are preserved; provider revisions changed and are recorded. The other
20 immediate source entries and six existing archive entries are unchanged.
No deletions or overwrites. Current scan references, private results,
created-folder identity and reverse mappings are retained in
`.local/B02g-results.md` and its manifest.

## B02h approved and completed — October 27, 2026

User response to the concrete revision 1 study-filing proposal: "approved".
All three files moved/renamed into the existing subject folders; independent
post-move SHA-256 checks and provider content hashes match the reviewed originals.
File IDs, sizes and client modification times are preserved. No folders were
created. All other 17 source entries and 120 existing destination entries are
unchanged. The approved metadata-only physics catalog refresh completed with
3,686 records, no scan errors and all three new paths present. Selected local
entries are zero-byte Dropbox placeholders; cloud bytes were verified separately.
Private results, index snapshots, current scan references and reverse mappings
are in `.local/B02h-results.md` and its manifest.

## BK03 approved and completed — October 26, 2026

User response to the concrete revision 1 two-book filing proposal: "approved".
The three specified literature folders were created and both PDFs moved with
their filenames preserved. Local SHA-256 hashes and sizes match; staging source
paths are absent. Dropbox cloud names, paths and sizes are verified, with provider
IDs and revisions recorded. Cloud content hashes were not retrieved. The private
book catalog now references the canonical destinations and their subject folders.
All 79 pre-existing immediate Studies entries retain their stable metadata; no
overwrites, merges, sharing changes or unrelated cleanup occurred. The two
unacquired titles were excluded. Private approval, folder identities, integrity
evidence and reverse mappings are in
`.local/books-2026-10-26-irish/BK03-results.txt` and its manifest.

## BK05 approved and completed — November 9, 2026

User response to the concrete revision 1 one-book filing proposal: "approved".
The selected PDF moved with its approved descriptive name into the existing
chemistry folder. Its local SHA-256 and size match the staged download, and the
staging source is absent. Dropbox independently confirms its name, path and
size; an independent cloud content hash was not retrieved. All 11 pre-existing
immediate destination entries are unchanged. No folders were created, and no
overwrites, merges, deletions or sharing changes occurred. The private holding
now points to Dropbox, and the approved physics filename-index refresh contains
3,687 records without scan errors and includes the new path. The two exact custom
editions remain unacquired; the filed adaptation is identified separately.
Private approval, scan evidence, index snapshots, results and reverse mapping
are in `.local/books-2026-11-09-mit-3091/BK05-results.md` and its manifest.

## B02i approved and completed — November 16, 2026

The user approved revision 1: three exact moves and renames, three folder
creations, and a metadata-only physics catalog refresh. All three files retain
their provider IDs, sizes and client modification times; post-move SHA-256
and provider content hashes match. The other 14 immediate desktop entries
and preexisting destination entries are unchanged. The catalog includes the
magazine and has 3,691 records with no scan errors. The magazine is a local
placeholder; its cloud bytes were verified separately. No deletions, merges
or overwrites. Exact paths, identities and undo steps are in
`.local/B02i-results.md` and its manifest.

## B02j approved and completed — November 21, 2026

The user approved revision 1: two exact Word-document moves and renames into
existing folders, retaining the study excerpt with its recorded linked-figure
limitations and archiving the unfilled publication template. Both independently
retrieved post-move SHA-256 and provider content hashes match the reviewed
originals. Stable file IDs, sizes and client modification times are preserved;
provider revisions changed and are recorded. Twelve other immediate desktop
entries and four existing destination entries are unchanged. No new folders,
deletions, overwrites, format conversions or physics-index changes occurred.
Private holdings now reference the verified destinations. Exact paths, approval,
scan evidence, results and reverse mappings are in `.local/B02j-results.md`
and its manifest.

## Rubidium article filing completed — December 1, 2026

The user approved revision 1 of the one-file article filing into the existing optics folder. The descriptive rename preserves the reviewed local SHA-256 and size; the original path is absent and all 23 pre-existing entries are unchanged. Dropbox name/path/size are confirmed; cloud bytes were not independently hashed. The private article record, experiment source locator and metadata-only physics filename index are updated. No new folders, overwrites, sharing changes or learner-progress events occurred. Exact approval, verification and reverse mapping are in `.local/papers-2026-12-01-rubidium/filing-results.json` and its manifest.

# Paired A/B authoring workflow (revision after contact-sheet feedback, 2026-12-24)

Status: May 2026 TZ1 MAI SL P1 is a draft, NOT approved for publishing. The course-selector development branch remains separate from main. Do not upload this draft before corrected contact sheet and user approval.

## Search before authoring
1. Find the English-only official SL question paper and markscheme. Extract question and markscheme data by question number.
2. Search the complete existing HL Version A bank using normalized stem, prompt, numerical givens, tables, part structure and marks. Prioritize same session/zone/paper, then search all sessions. Confirm candidate matches against the actual SL paper and SL markscheme (including alternative methods, marks and notes). Do not reuse a merely similar question unchanged.
3. For exact shared questions, reuse the approved HL B question, solution and B figure files together. Assign course-local question IDs and SL source metadata, verify SL syllabus tags, and retain provenance of the HL question reused. If structured subparts differ, normalize to the official SL structure and verify every mark allocation. A shared HL image may be reused on A only after comparison with the SL source figure. No HL-only method or content should be introduced into an SL markscheme.
4. Author remaining A/B pairs together, retaining official A text and marks; produce B values, diagrams and solutions consistent with the established variant bank. Recalculate both and record checks.

## Figure and image workflow
- Existing MAI HL Version A pipeline uses clean PDF crops (both diagrams and photographic illustrations); Version B uses separately created diagrams or approved replacement images. Preserve that distinction unless Ben requests a change. Crop figure only, leaving surrounding text in HTML.
- 'diagram not to scale' is a separate paragraph of class nts, directly before the figure where printed in the source; never bake it into a PNG. Do not add it if not present in the source.
- Reuse shared, existing B figures when the question matches. Keep genuinely new B contextual images realistic: use an appropriate CC0/public-domain photograph with source and licence recorded, or an original generated photographic image if suitable, not amateur clip art. No A photos copied into B.
- Run the collision audit, inspect the rendered images at print size, and independently verify all values/geometry. Passing an automated audit does NOT indicate a numerical visual review score.
- Pair A/B images in randomized X/Y order, send them to a fresh reviewer without context or key, and record actual scores and defects. Use the existing HL blind-review protocol; iterate, and reserve approval until Ben has seen the contact sheet. Never report a score when a reviewer was not run. For future new figures, aim for the user's established high visual standard; if not reached, explicitly report and fix or request approval rather than silently accepting.
- Validate paper total, part marks, markscheme alternatives, code mapping, given/answer checks, KaTeX, asset integrity, site rendering and print preview. No main merge until explicitly approved.

## Confirmed reuse candidates for May 2026 TZ1 SL P1
Latest available local MAI HL bank: Dec 21 author snapshot, 458 A and 458 B questions. Normalized question text matching identifies five shared questions:
| SL | HL (May 2026 TZ1 P1) | Action |
|---|---|---|
| Q5 | Q1 | Reuse B, confirm SL source |
| Q6 | Q2 | Reuse B and spider-room figure; confirm SL A figure |
| Q7 | Q3 | Reuse B, reconcile grouped (d) vs separate (d)(i)/(ii) representation |
| Q11 | Q5 | Reuse B, confirm SL source |
| Q13 | Q6 | Reuse B and road figure; confirm SL A figure |
Eight remaining questions need individual comparison/authoring. The existing HL A spider and road figures are PDF crops. Historical HL blind-review log: spider B 6 → 8; road B 8 → 6 (third fix published without a third review). Fresh visual review required for the corrected SL sheet. No blind scores exist for the four newly made SL B figures; zero automated collision issues only. Replace the coin jar illustration before review.

## Next
Correct draft and review sheet, then wait for user approval. Proceed with TZ1 P2, TZ2 P1/P2, TZ3 P1/P2, then prior years using this same reuse-first workflow.

## Revision completed — 24 Dec 2026
Read existing repo README, HANDOFF, VERSION-B, markscheme tally, build_b solver verifier, crop/figure tools and blind-review script before editing. Reuse executed on all five candidates, with existing HL numerical solvers rerun on the actual B questions. Q7 structured as di/dii in both versions; Q13 removed HL-only vector route. Removed captions from official SL crops and supplied separate nts HTML; Q2 redrawn without caption; copied HL room and road B art unchanged. Q3 photographic-quality original generated and saved. All 13 pairs (80 marks per version), markscheme alternatives, part structure, syllabus tags, KaTeX and per-location figure counts passed. Fresh randomized blind reviewer gave B scores 9.0, 8.5, 8.5, 8.5; see review/figure-reviews.md. Corrected four-page contact sheet saved; user approval pending. No branch commit or main merge. Browser click-through remains to be performed in a runnable environment before publication.

## Approved workflow rule (Ben, 24 Dec 2026)
For new Version B contextual photos, use original AI-generated photographic-quality images when appropriate. Record generation provenance and original asset; require the genuine randomized blind review to pass the existing visual-quality gate. Use appropriately licensed stock imagery only when needed. Mathematical diagrams remain deterministic, data-driven and auditable. Ben approved the revised May 2026 TZ1 MAI SL P1 contact sheet and exam on 24 Dec 2026; no main merge is authorized.

## Question titles (24 Dec 2026)
Use short context-based question titles for both versions: people, places, objects or scenario details when available. For abstract questions, describe the object or given information rather than identifying the requested technique, calculation or conclusion. Never reveal the solution method in the student-facing title. Check the title against the final question text (including reused HL content) and synchronize the session data and manifest index. Example: "Otto’s food truck", not "Closest point on a road to a factory". Review all question titles during each paper's paired A/B quality gate.

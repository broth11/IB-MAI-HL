# IB Mathematics multi-course development

## Branch and scope

The course selector lives in the existing shared exam engine, `past-papers/index.html`. With no legacy hash or shared-set parameters, the landing page shows four course choices. Legacy MAI HL URLs with their existing hashes and share parameters still use the HL bank. MAI SL is a development preview; MAA HL and MAA SL remain planned.

Course-specific assets are isolated below `past-papers/courses/mai-sl/`. The HL assets remain unchanged at their original paths. Both bank versions use the prior encrypted bank format; the same password selection behavior is retained, and themes are shared. Saved sets, learned topics and topic selections use course-specific storage. SL shows only SL codes and Papers 1 and 2. Shared URLs carry the selected course.

## May 2026 TZ1 source intake (English only)

| Paper | Official question file | Official markscheme | Questions | Marks |
|---|---|---|---:|---:|
| P1 | Mathematics_applications_and_interpretation_paper_1_TZ1_SL.pdf | Mathematics_applications_and_interpretation_paper_1_TZ1_SL_markscheme.pdf | 13 | 80 |
| P2 | Mathematics_applications_and_interpretation_paper_2_TZ1_SL.pdf | Mathematics_applications_and_interpretation_paper_2_TZ1_SL_markscheme.pdf | 5 | 80 |

Confirmed files from the school's supplied 2026 May Past Papers collection. Exclude suffixes for non-English files. Do not commit raw source PDFs or passwords; use the existing encrypted bank format.

## Current status

- Shared course-selector and routing foundation implemented.
- Pilot: TZ1 Paper 1 Q1 transcribed into Version A; separate independently calculated Version B question in the same schema. Both have marks, SL 3.1 tagging and M/A marking steps.
- P1 Q2–Q13 and P2 Q1–Q5 are not yet authored; the UI explicitly marks the SL bank as incomplete.
- Validate the full P1 and P2 before removing the preview notice.
- Next: May 2026 TZ2, then TZ3, then prior years in reverse chronology.

## Quality gate

Apply the existing HL bank-tools process: verbatim English official transcription, exact marks/part labels and markscheme alternatives, course-correct syllabus tags, checks against source pages, independent calculations, KaTeX validation, figure crop review for A and freshly drawn, independently reviewed figures for B, contact sheets, and full browser clickthrough. Do not publish a full paper until all questions and marks reconcile. Target the same diagram quality and review standard as the earlier MAI HL batches.

During this pilot, Q1 A/B numerical values and mark totals were independently checked, and all math fragments passed strict KaTeX parsing. Browser regression testing is still required. No change to main or live deployment.

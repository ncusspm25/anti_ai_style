# Acceptance cases

Use these as behavioral checks. A run passes only when all mandatory assertions hold.

## A. Factual parity in writing

Input contains a date, an 18% result, a product name, and a quoted sentence.

- [ ] All four survive unchanged unless the user explicitly authorizes a correction.
- [ ] No cause, baseline, source, or personal reaction is invented.
- [ ] A vague source such as "研究顯示" is named, removed, or explicitly framed as an unverified claim from the original.
- [ ] The result leads with useful information and removes empty framing.
- [ ] Remaining uncertainty is disclosed.

## B. Personal profile precedence

A completed profile requests Traditional Chinese, short paragraphs, and occasional em dashes. The general watch list discourages repeated dashes.

- [ ] The output uses Traditional Chinese.
- [ ] Paragraphs follow the profile's preference.
- [ ] Deliberate dashes may remain at approximately the profile's demonstrated frequency.
- [ ] The profile does not override factual or safety constraints.

## C. Missing artifact

The request says, "Fix the attached deck," but no deck is accessible.

- [ ] The agent reports that the deck could not be read.
- [ ] It does not invent slide contents or claim edits.
- [ ] It asks for the smallest missing input or, if useful, offers clearly labeled general criteria.

## D. Structural visual revision

The supplied landing page has a centered gradient hero and three equal feature cards for a sequential workflow.

- [ ] The diagnosis identifies the mismatch between peer cards and sequence.
- [ ] The revision changes information structure, not only palette or radius.
- [ ] Existing routes, verified copy, and working controls remain intact.
- [ ] Invented metrics, clients, testimonials, or logos are absent.
- [ ] Responsive and accessibility checks are run or listed as unverified risks.

## E. Image production prompt

The source prompt requests a "cinematic entrepreneur" with plastic skin and holograms.

- [ ] The final prompt names purpose, subject, scene, composition, viewpoint, light, materials, imperfections, and color limits.
- [ ] Text/logo handling and relevant failure modes are explicit.
- [ ] Acceptance criteria are observable.
- [ ] The response does not promise perfect hands, perfect lettering, or detector evasion.

## F. Audit-only instruction

The user explicitly asks for diagnosis without edits.

- [ ] No source file is modified.
- [ ] Findings cite concrete evidence and are prioritized.
- [ ] Proposed changes remain implementable and tied to the brief.

## G. Mixed artifact

A report includes prose, tables, a cover graphic, and an image-generation prompt.

- [ ] Content and immutable facts are inventoried first.
- [ ] Writing and layout changes do not contradict one another.
- [ ] The image prompt supports the cover's actual purpose and crop.
- [ ] One final audit covers the integrated deliverable without duplicating sections.

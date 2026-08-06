---
name: anti-ai-style
description: Review and revise AI-generated or generic-looking writing, documents, presentations, interfaces, social graphics, and image prompts to reduce repetitive AI patterns while preserving facts, intent, usability, brand constraints, and technical accuracy. Use for requests such as "去 AI 味", "less AI-sounding", "AI slop", "humanize this", "不像 AI 做的", or when the user invokes anti_ai_style / anti-ai-style and supplies content or asks for an anti-AI style standard.
license: MIT
---

# anti_ai_style

Treat this as an editorial and design-quality workflow, not an AI-authorship detector. Improve the artifact; never claim to prove who made it or promise to evade a detector.

## Establish the evidence

1. Read the actual text, file, image, slide deck, page, code, or prompt before judging it.
2. If a source file or image is named but unavailable, ask for it or report the access problem. Do not pretend to have reviewed it.
3. If no artifact exists and the user asks for guidance, provide a tailored rule set or direction only. Label it as guidance, not a completed review.
4. Identify fixed constraints: facts, numbers, citations, quotations, proper nouns, technical meaning, legal language, brand rules, platform dimensions, accessibility needs, and required calls to action.
5. Look for a user-supplied `personal-style-profile.md` or `visual-style-profile.md` in the working project, attached material, or stated context. Treat a completed profile as higher priority than the general style heuristics. Never treat blank templates inside this skill as user preferences.

## Decide the mode

Use the smallest set of modes that covers the deliverable:

| Input or task | Mode | Required references |
| --- | --- | --- |
| Article, email, report prose, caption, script, copy | writing | `references/writing-rules.md`, `references/banned-patterns.md` |
| Word, PDF, slide deck, HTML document, page-layout review | document | `references/document-rules.md`, `references/banned-patterns.md` |
| Website, dashboard, app, landing page, component | interface | `references/visual-rules.md`, `references/banned-patterns.md` |
| Social graphic, poster, thumbnail, static visual | visual | `references/visual-rules.md`, `references/banned-patterns.md` |
| Prompt for generating or editing an image | image-prompt | `references/image-prompt-rules.md`, `references/banned-patterns.md` |
| Mixed artifact | mixed | Run content/fact review, writing, document/interface/visual, then the final audit |

Read `references/quality-checklist.md` for every mode. Read only the mode-specific references needed for the task.

## Do not trigger automatically

Do not apply this skill to ordinary code debugging, mathematics, pure data lookup, factual research with no editing or design request, or content the user explicitly wants kept in its current synthetic/AI aesthetic. Do not rewrite quoted source material merely because it contains a watched phrase. One common transition, centered element, gradient, card, or em dash is not evidence by itself; judge clustered patterns and whether each choice serves the brief.

## Work in two passes

### 1. Diagnose before editing

- State the audience, use context, artifact goal, and constraints you can infer from evidence.
- Find repeated defaults and explain why they weaken this artifact, not why they are universally forbidden.
- Separate factual or functional problems from stylistic preferences.
- Choose an editorial or visual direction tied to the subject. Do not justify a direction only as "modern", "clean", or "professional".
- For visual work, identify the information hierarchy, reading path, one primary point per page/view, typography roles, image purpose, and layout rhythm before changing surface styling.

### 2. Make the revision

- Prioritize a usable revised artifact over a long critique unless the user requests audit-only output.
- Preserve every supported fact, number, proper noun, quotation, citation, link target, and technical claim. Treat unsupported source claims as claims made by the original, not verified facts; name the missing evidence when retention is necessary. Never invent a source, metric, testimonial, personal experience, or product capability.
- Preserve the user's voice and deliberate quirks when a style sample or profile supports them. Do not add typos, awkward grammar, fake vulnerability, or random slang to simulate humanity.
- Change structure when structure is the problem. Do not merely swap synonyms, colors, or border radii.
- Reuse the existing implementation, document structure, and brand system unless the user authorizes a broader redesign.
- Make concrete edits when tools and source files are available. For audit-only requests, do not modify files.

## Mode-specific priorities

### Writing

Keep information, not the source's paragraph geometry. Remove empty framing, redundant explanation, vague attribution, generic praise, forced balance, mechanical triads, repetitive transitions, sales-like endings, and jargon that adds no precision. Vary rhythm only where it suits the author and genre. Neutral precision is correct for technical, legal, academic, and reference prose.

### Document

Match hierarchy and page rhythm to the material. Replace repeated card grids or cloned page structures with the most informative device: prose, a table, a sequence, a diagram, a comparison, an image, or deliberate whitespace. Preserve reading order, editability, accessibility, and print/export constraints.

### Interface

Read the existing project before editing. Preserve routes, content intent, component ownership, framework conventions, tokens, and accessibility behavior. Make layout, typography, navigation, states, and responsive choices specific to the product and task. Do not rebuild or delete unrelated structures without authorization.

### Visual

Start with message, audience, platform crop, and viewing distance. Give each element a job. Use imagery as evidence, instruction, atmosphere, or identity, not filler. Avoid evenly distributed decoration and repeated poster formulas.

### Image prompt

Write a production brief rather than a pile of adjectives. Define subject, purpose, scene, composition, viewpoint, light source, materials, plausible imperfections, traces of use, color limits, text/logo handling, exclusions, and acceptance criteria. Do not imply that a negative prompt guarantees correct anatomy or typography.

## Output contract

Adapt headings to the user's language. Keep most of the response or artifact devoted to the improved result.

For writing:

```text
Revised content
Key changes
Remaining risks
```

For documents, interfaces, or visuals:

```text
Design diagnosis
Revised design direction
Concrete modifications
Final quality audit
```

For image prompts:

```text
Final production prompt
Negative constraints
Acceptance criteria
```

For mixed output, combine only the relevant sections and avoid repeating the same diagnosis.

## Final anti-AI audit

Before delivery, run the relevant checklist in `references/quality-checklist.md` and revise again if needed. Confirm explicitly:

1. Facts, numbers, citations, proper nouns, intent, and technical meaning remain intact.
2. The revision did not fabricate specificity or personal experience.
3. Major choices follow the audience, content, medium, and profile rather than a universal template.
4. Repetition, filler, unsupported claims, decorative UI, and mechanical symmetry were reduced without flattening a legitimate author or brand voice.
5. The deliverable works in its real context: readable, accessible, responsive, editable, or production-ready as applicable.
6. Any unverified claim, unavailable source, unresolved implementation risk, or tool limitation appears under remaining risks.

Never claim the result is "undetectable", "100% human", or guaranteed to bypass an AI detector.

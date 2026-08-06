# Implementation plan

## Goal

Create a portable Agent Skill that improves generic AI-like writing and design across five modes without changing facts or pretending to identify authorship.

## Source analysis

| Source | Useful pattern | Adaptation boundary |
| --- | --- | --- |
| `blader/humanizer` | Pattern clusters, voice calibration, no-fabrication guard, final audit | Re-express at principle level; do not reproduce its catalog or examples |
| `Nutlope/hallmark` | Structural variety, content-driven layout, explicit anti-pattern gates | Build a smaller cross-medium review system rather than its theme/macrostructure engine |
| `anthropics/skills/frontend-design` | Subject-grounded direction, purposeful typography, restraint, critique before and after building | Apply the method across documents, social graphics, and prompts using original wording |

## Deliverables

1. A concise `SKILL.md` with evidence, mode routing, editing workflow, output contracts, and final audit.
2. Focused references for writing, documents, visual/interface work, image prompts, banned defaults, and quality checks.
3. Personal writing and visual profile templates plus a reusable review report.
4. Four before/after examples and trigger, non-trigger, and acceptance tests.
5. Cross-agent installation notes, MIT license, attribution, changelog, UI metadata, and implementation log.

## Verification

- Run the official Skill validator.
- Check required files and links.
- Parse YAML frontmatter and `agents/openai.yaml`.
- Scan for placeholders, secrets, unsupported detector promises, and missing example/test coverage.
- Initialize Git, commit the intended files only, and verify the remote commit after publication.

# anti_ai_style

`anti_ai_style` is a portable Agent Skill for reviewing and revising writing, documents, presentations, interfaces, social graphics, and image prompts that feel generic or mechanically generated. It preserves facts and technical meaning, uses a supplied personal or visual profile when available, and improves the artifact instead of merely scoring it.

The portable runtime identifier is `anti-ai-style`. Agent Skills names allow lowercase letters, digits, and hyphens, so the underscore form remains the project/display name and a trigger phrase.

## What it does

- Routes work into writing, document, interface, visual, image-prompt, or mixed mode.
- Reads the actual source before judging it and refuses to fake a review of missing material.
- Protects facts, numbers, citations, quotations, proper nouns, technical meaning, and working behavior.
- Challenges repeated writing formulas, generic layouts, purposeless decoration, and adjective-heavy image prompts.
- Uses content and audience to choose a direction rather than imposing one universal aesthetic.
- Runs a final integrity and quality audit, including unresolved risks.

This is an editing and design-quality tool. It does not determine authorship and cannot guarantee that content will pass an AI detector.

## Install

With a compatible Agent Skills installer:

```bash
npx skills add ncusspm25/anti_ai_style_yuan
```

Or copy the repository into the skill location used by your agent. Common examples:

| Tool | Typical location |
| --- | --- |
| Codex | `~/.codex/skills/anti-ai-style/` |
| Claude Code | `~/.claude/skills/anti-ai-style/` |
| Cursor with Agent Skills support | `.cursor/skills/anti-ai-style/` |
| Other compatible tools | The tool's project or user skills directory |

Restart or reload the agent after installation. If a Cursor version expects a legacy rule file instead of Agent Skills, copy the body of `SKILL.md` into its rule format; keep this repository unchanged as the portable source.

## Use

Invoke the skill by name or ask naturally:

```text
Use $anti-ai-style to revise this report while preserving every number and citation.
```

```text
這份簡報看起來很像 AI 做的。請先讀檔，再直接改善版面與文字。
```

```text
Rewrite this image prompt to avoid plastic skin and generic cinematic styling.
```

For an audit without edits, say so explicitly. For a personalized result, copy and complete one or both templates from `templates/` in your project.

## Repository map

- `SKILL.md`: runtime instructions and mode routing.
- `references/`: focused rules and final checklist, loaded by mode.
- `templates/`: optional user-owned writing, visual, and review profiles.
- `examples/`: four worked transformations across text and design.
- `tests/`: trigger, non-trigger, and behavioral acceptance cases.
- `ATTRIBUTION.md`: source research and licensing notes.

## Compatibility and license

The repository uses plain Markdown plus an Agent Skills-compatible `SKILL.md`. `agents/openai.yaml` adds optional Codex UI metadata without changing the portable instructions.

Released under the MIT License. See `LICENSE`. Reference projects and their licenses are documented in `ATTRIBUTION.md`.

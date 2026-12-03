<p align="center">
  <img src="assets/hero.png" alt="anti_ai_style - Portable anti-slop editorial and design workflow skill" width="100%" />
</p>

<p align="center">
  <strong>Language:</strong>
  <a href="README.md">English</a> |
  <a href="docs/zh-TW/README.md">繁體中文</a>
</p>

<p align="center">
  <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/version-v1.0.0-E07856?style=flat" alt="Version v1.0.0" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT license" /></a>
  <img src="https://img.shields.io/badge/dependencies-zero-2ea44f" alt="Zero dependencies" />
  <a href="tests/acceptance-cases.md"><img src="https://img.shields.io/badge/tests-3%20suites-2ea44f" alt="3 test suites" /></a>
</p>

<p align="center">
  <a href="https://github.com/ncusspm25/anti_ai_style"><img src="https://img.shields.io/github/stars/ncusspm25/anti_ai_style?style=flat" alt="GitHub stars" /></a>
  <a href="https://github.com/ncusspm25/anti_ai_style/forks"><img src="https://img.shields.io/github/forks/ncusspm25/anti_ai_style?style=flat" alt="GitHub forks" /></a>
  <a href="https://github.com/ncusspm25/anti_ai_style/issues"><img src="https://img.shields.io/github/issues/ncusspm25/anti_ai_style?style=flat" alt="GitHub issues" /></a>
  <a href="https://github.com/ncusspm25/anti_ai_style/commits/main"><img src="https://img.shields.io/github/last-commit/ncusspm25/anti_ai_style?style=flat" alt="Last commit" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/-Markdown-000000?logo=markdown&logoColor=white" alt="Markdown" />
  <img src="https://img.shields.io/badge/-Codex-10A37F" alt="Codex" />
  <img src="https://img.shields.io/badge/-Claude%20Code-D97757" alt="Claude Code" />
  <img src="https://img.shields.io/badge/-Antigravity-4285F4" alt="Antigravity" />
  <img src="https://img.shields.io/badge/-Cursor-181717" alt="Cursor" />
</p>

> [!WARNING]
> **Editorial craft, not an AI-detector bypass.** Install `anti_ai_style` only from [github.com/ncusspm25/anti_ai_style](https://github.com/ncusspm25/anti_ai_style). This skill improves writing, layouts, interfaces, and image prompts while protecting verified facts; it never determines authorship or claims that output is "undetectable" by AI classifiers.

## Quick Links

<div align="center">

<table aria-label="anti_ai_style primary links">
<tr>
<td width="33%" align="center">
  <a href="#install-anti-ai-style">
    <img src="assets/icons/install.svg" height="42" alt="Install anti_ai_style" /><br />
    <strong>Install Guide</strong>
  </a><br />
  <sub>Portable Markdown · Zero deps</sub>
</td>
<td width="33%" align="center">
  <a href="SKILL.md">
    <img src="assets/icons/architecture.svg" height="42" alt="Workflow and Modes" /><br />
    <strong>Modes &amp; Rules</strong>
  </a><br />
  <sub>6 modes · 6 focused rulebooks</sub>
</td>
<td width="33%" align="center">
  <a href="docs/zh-TW/README.md">
    <img src="assets/icons/docs.svg" height="42" alt="Traditional Chinese Docs" /><br />
    <strong>繁體中文說明</strong>
  </a><br />
  <sub>安裝步驟 · 模式表 · 範例與授權</sub>
</td>
</tr>
</table>

</div>

<sub>**100% portable, MIT-licensed.** Plain Markdown Agent Skill (`anti-ai-style`) with optional Codex metadata (`agents/openai.yaml`).</sub>

<p align="center"><a href="#install-anti-ai-style">Jump to install ↓</a></p>

# anti_ai_style

`anti_ai_style` is a portable Agent Skill for reviewing and revising writing, documents, presentations, interfaces, social graphics, and image prompts that read or look mechanically generated. It preserves facts, citations, and working behavior, honors user-supplied style profiles, and revises the actual artifact instead of emitting a superficial score.

```text
read actual source -> diagnose structure & clusters -> revise in 2 passes -> verify facts & risks
```

The portable runtime identifier is `anti-ai-style` (Agent Skills names allow lowercase letters, digits, and hyphens), while `anti_ai_style` remains the repository name and natural trigger phrase (alongside `"去 AI 味"`, `"less AI-sounding"`, `"AI slop"`, `"humanize this"`).

> Fix structure and evidence first. Never invent proof to sound human.

| Included | Count | What it gives you |
| --- | ---: | --- |
| Mode router | 1 (`SKILL.md`) | Evidence-first intake, 6-mode routing, non-trigger boundaries, and final quality audit |
| Focused rulebooks | 6 (`references/`) | Targeted guidance for writing, documents, visuals/UI, image prompts, banned patterns, and final QA |
| Style & report templates | 3 (`templates/`) | User-owned `personal-style-profile.md`, `visual-style-profile.md`, and `review-report.md` |
| Worked transformations | 4 (`examples/`) | Concrete before/after examples for prose, documents, visuals, and image prompts |
| Behavioral checks | 3 (`tests/`) | Trigger, non-trigger, and 7-scenario acceptance checklists |
| Attribution log | 1 (`ATTRIBUTION.md`) | Transparent upstream research notes and MIT / Apache-2.0 license records |

## Install anti-ai-style

> [!IMPORTANT]
> Requires an Agent Skills-compatible client (Codex, Claude Code, Antigravity, Cursor, or similar). Zero packages, scripts, or API keys are added by this skill.

### Recommended: Agent Skills CLI

```bash
npx skills add ncusspm25/anti_ai_style
```

### Manual install by harness

<details>
<summary><strong>Codex, Claude Code, Antigravity &amp; Cursor paths</strong></summary>

Clone or copy the repository into the skills directory used by your harness:

| Tool | Typical location |
| --- | --- |
| Codex | `~/.codex/skills/anti-ai-style/` |
| Claude Code | `~/.claude/skills/anti-ai-style/` |
| Antigravity | `~/.agents/skills/anti-ai-style/` |
| Cursor (Agent Skills) | `.cursor/skills/anti-ai-style/` |
| Other compatible tools | Project or user skills directory |

```bash
git clone https://github.com/ncusspm25/anti_ai_style.git ~/.agents/skills/anti-ai-style
```

Restart or reload the agent after copying. If a legacy Cursor build expects a rule file instead of Agent Skills, copy the body of `SKILL.md` into its rule format while keeping this repo as the canonical source.

</details>

## Start Using anti_ai_style

Invoke `$anti-ai-style` or ask naturally in English or Traditional Chinese:

```text
Use $anti-ai-style to revise this report while preserving every number and citation.
```

```text
這份簡報看起來很像 AI 做的。請先讀檔，再直接改善版面與文字。
```

```text
Rewrite this image prompt to avoid plastic skin and generic cinematic styling.
```

For audit-only feedback without editing files, say so explicitly. For personalized voice or brand defaults, copy `templates/personal-style-profile.md` or `templates/visual-style-profile.md` into your project and fill only what applies (blank templates are ignored).

### Mode Routing

| Input or task | Mode | References loaded |
| --- | --- | --- |
| Article, email, report prose, caption, script, copy | `writing` | `references/writing-rules.md`, `references/banned-patterns.md` |
| Word, PDF, slide deck, HTML document, page layout | `document` | `references/document-rules.md`, `references/banned-patterns.md` |
| Website, dashboard, app, landing page, component | `interface` | `references/visual-rules.md`, `references/banned-patterns.md` |
| Social graphic, poster, thumbnail, static visual | `visual` | `references/visual-rules.md`, `references/banned-patterns.md` |
| Prompt for generating or editing an image | `image-prompt` | `references/image-prompt-rules.md`, `references/banned-patterns.md` |
| Mixed deliverable | `mixed` | Content/fact review + relevant modes + single unified audit |

Every mode concludes with [references/quality-checklist.md](references/quality-checklist.md).

## What's Inside

```text
anti_ai_style/
|-- assets/
|   |-- hero.png                          # Repository hero banner
|   |-- icons/                            # Quick-link SVG icons
|-- SKILL.md                              # Core two-pass workflow & mode router
|-- agents/openai.yaml                    # Optional Codex UI metadata
|-- references/                           # 6 mode-specific rulebooks & checklist
|-- templates/                            # Personal style, visual style & report templates
|-- examples/                             # 4 worked before/after transformations
|-- tests/                                # Trigger, non-trigger & acceptance checklists
|-- docs/zh-TW/README.md                  # Traditional Chinese README
|-- ATTRIBUTION.md                        # Upstream research inputs & license notes
|-- CHANGELOG.md
|-- LICENSE
```

## Guardrails & Non-Triggers

- **Read actual evidence first:** Refuses to review missing files or claim edits on unreadable artifacts.
- **No fabricated specificity:** Preserves numbers, quotes, citations, and proper nouns; never invents metrics, testimonials, or personal anecdotes.
- **Profile precedence:** User-completed style profiles override general heuristics without overriding facts or safety rules.
- **Do not trigger automatically on:** Ordinary code debugging, mathematics, pure data lookups, non-editorial research, or tasks where the user explicitly requests a synthetic aesthetic.

## Evaluation Cases

Behavioral test suites under `tests/` cover:
- [Trigger cases](tests/trigger-cases.md)
- [Non-trigger cases](tests/non-trigger-cases.md)
- [Acceptance cases (A–G)](tests/acceptance-cases.md) — factual parity, profile precedence, missing artifact refusal, structural UI revision, production image prompts, audit-only safety, and mixed deliverables.

## Attribution & License

Released under the [MIT License](LICENSE). Research influences from `blader/humanizer` (MIT), `Nutlope/hallmark` (MIT), and `anthropics/skills` (`frontend-design`, Apache-2.0) are documented transparently in [ATTRIBUTION.md](ATTRIBUTION.md).

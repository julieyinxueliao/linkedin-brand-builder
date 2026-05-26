# LinkedIn Brand Builder — Claude Code Skill

A Claude Code skill that helps subject matter experts build their LinkedIn presence and become recognized thought leaders — grounded in their real expertise, experience, and voice.

## What it does

This skill takes a professional through a structured flow:

1. **Fast onboarding** — 2 questions + pulls your LinkedIn profile directly from your logged-in browser via Claude in Chrome
2. **Source intake** — reads your resume, portfolio, case studies, meeting notes, or any raw material you share
3. **Profile summary** — builds a concise expert profile with your core expertise areas, voice themes, and unique advantages
4. **Voice + Content Pillars** — derives your writing voice and 3–4 content pillars specific to your domain from your actual source material
5. **Sample posts** — generates 2 draft posts with critique and immediate revision, then collects your feedback one question at a time
6. **Monthly calendar** — builds a 4-week content plan weighted by pillar, grounded in your source material

Every post is grounded in real expertise and real experience — not generic professional content.

## Content pillar types

| Type | Focus | Calendar share |
|---|---|---|
| Thought leadership | Industry insights, market observations, contrarian POVs | 20–30% |
| Proof / Stories | Real projects, outcomes, decisions, before/after | 30–40% |
| How-To / Expertise | Frameworks, processes, behind-the-scenes of how you work | 30–40% |
| Conversation | Discussion prompts, research asks, community building | 10–15% |

## Installation

### Global (callable from anywhere)

```bash
mkdir -p ~/.claude/skills/references
cp linkedin-brand-builder.md ~/.claude/skills/linkedin-brand-builder.md
cp references/templates.md ~/.claude/skills/references/templates.md
```

### Project-local (only works inside a specific project folder)

```bash
mkdir -p .claude/skills/references
cp linkedin-brand-builder.md .claude/skills/linkedin-brand-builder.md
cp references/templates.md .claude/skills/references/templates.md
```

## Requirements

- [Claude Code](https://claude.ai/code) installed
- [Claude for Chrome extension](https://chromewebstore.google.com/detail/claude-for-chrome/eeohchogggcfngcoekdkajmkcjobdkck) installed and signed in — required to pull your LinkedIn profile from your logged-in browser

## Usage

Once installed, run the skill from any Claude Code session:

```
/linkedin-brand-builder
```

Or just describe what you want — the skill triggers automatically on phrases like:
- "help me with LinkedIn"
- "build my personal brand"
- "write a LinkedIn post"
- "turn this into a post"
- "monthly content plan"

## File structure

```
linkedin-brand-builder/
├── README.md
├── linkedin-brand-builder.md    ← main skill file
└── references/
    └── templates.md             ← output templates for all deliverables
```

## Design principles

- **Minimize questions** — infer aggressively from sources, ask the user to confirm or correct
- **Recency filter** — defaults to the last 2–3 years of experience; older material only surfaced if uniquely differentiating
- **Source-grounded** — every post draft draws from real material the user provides, not invented examples
- **Voice-matched** — posts sound like the user, not generic LinkedIn content
- **Critique + revise** — every draft includes a critique with the suggested edit applied immediately

## Built by

[Julie Liao](https://www.linkedin.com/in/julie-yinxue-liao/) — built with Claude Code

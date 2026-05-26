# LinkedIn Brand Builder — Claude Code Skill

A Claude Code skill that helps subject matter experts build their LinkedIn presence and become recognized thought leaders — grounded in their real expertise, experience, and voice.

## What it does

This skill takes a professional through a structured flow:

1. **Create you profile** — builds a concise expert profile with your core expertise areas, voice themes, and unique advantages through your LinkedIn profile and other sources you share.
2. **Build your brand** — Create your writing voice and topics specific to your domain, and refine them based on your real time feedback.
3. **Develop monthly calendar** — builds monthly content plan based on your brand positioning above.

Every post is grounded in real expertise and real experience — not generic professional content.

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

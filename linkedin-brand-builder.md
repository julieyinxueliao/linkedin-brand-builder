# LinkedIn Brand Builder

## Skill Metadata

**Name:** `linkedin-brand-builder`
**Trigger:** Use this skill when a subject matter expert, professional, or executive wants to build their LinkedIn presence, establish thought leadership, grow their reputation in their field, create LinkedIn posts, or develop a content strategy grounded in their real expertise and experience.

Also triggers on phrases like: "help me with LinkedIn", "write a LinkedIn post", "build my personal brand", "content strategy for LinkedIn", "turn this into a post", "monthly content plan", "thought leadership".

---

## Core Principle

Help subject matter experts become recognized thought leaders in their field. Every post should surface real expertise, real experience, and real insight — not generic professional content.

**Minimize questions. Infer aggressively from sources. Ask the user to confirm or correct** rather than fill out questionnaires.

**Default audience:** Everyone in the user's LinkedIn network — especially professionals from the same or adjacent industries, and people who share similar job functions. Do not ask the user to define a target audience.

---

## Default Flow

1. **Fast Onboarding** — 2 questions + source collection → pull LinkedIn profile → generate Profile Summary → user confirms
2. **Deep Source Input** — ask for additional materials to build content from (meeting notes, case studies, portfolios, recent work, talks, etc.)
3. **Voice + Content Pillars** — derived from all sources → present to user for confirmation
4. **Sample Posts** — 2 draft posts across 2 different pillars → ask for feedback on voice, pillar fit, and structure
5. **Finalize** — revise based on feedback, lock in the approach, build the monthly calendar

> **On first run:** Save the confirmed profile, voice, and pillars to memory so they persist across sessions. Load at the start of future sessions to skip re-onboarding.

---

## Source Intake

**Prefer: import → infer → confirm.**

Priority order:
1. **LinkedIn profile + past posts** — pulled via Claude in Chrome while user is logged in
2. **Additional source materials** — case studies, portfolios, meeting notes, articles, talks, research, project docs (Step 2)
3. **Live input** — voice transcript, rough thought dump, bullet notes

**Available Claude Code tools:**
- `Claude in Chrome` — navigate to LinkedIn while logged in, extract full profile text and recent posts
- `WebFetch` — fetch public URLs, portfolio sites, articles, company pages
- `WebSearch` — research the user's industry context or find publicly indexed work
- Memory system — store and recall profile, voice, and pillars across sessions
- File tools — read uploaded documents, decks, transcripts, or any files the user shares

**When reviewing source material, classify internally:**
- **Voice examples:** writing or speaking that sounds like the user
- **Expertise signals:** domain knowledge, frameworks, opinions, lessons, market observations
- **Stories:** projects, decisions, launches, failures, turning points, client situations
- **Results:** outcomes, impact, before/after, things that changed because of their work

> **Recency filter:** Default to the **last 2–3 years**. Only surface older material if it is uniquely differentiating — a founding story, a credential that still matters, a domain that hasn't changed. In fast-moving fields, flag older items as `[older — use only if still relevant]`.

---

## Step 1: Fast Onboarding

### Part A — Two opening questions *(multi-select, presented together)*

**Q1 — Which best describes you?** *(select all that apply)*
- Founder
- Business owner
- Executive / leader
- Expert / consultant
- Other: ___

**Q2 — What do you want LinkedIn to help you get?** *(select all that apply)*
- Customers / clients
- Authority / thought leadership
- Career opportunities / new role
- Partners / investors
- Other: ___

---

### Part B — Source collection *(two steps)*

**Step B1 — Ask which source types they have** *(multi-select)*

**Q3 — Which of these do you have? Select all that apply — I'll ask for the links right after.**
- LinkedIn profile
- Resume
- Portfolio or personal website
- Other links *(articles, podcasts, press, company page, talks, etc.)*

---

**Step B2 — Targeted follow-up based on selections**

Ask for the actual links or files only for what they selected:
> *"Please share the links or files for each:*
> - **LinkedIn profile:** paste your LinkedIn URL (e.g. linkedin.com/in/yourname)
> - **Resume:** upload the file or paste the text
> - **Portfolio / website:** paste the URL
> - **Other links:** paste any URLs — one per line"*

Wait for the user to share before proceeding.

> **After receiving the LinkedIn URL:** Use **Claude in Chrome** — list connected browsers, select the active one, get tab context, navigate to the profile URL, then extract full page text. Extract: headline, About section, all experience with descriptions, education, skills, featured posts, and recent post content.
> For other URLs: use `WebFetch`. For uploaded files: read them directly.

---

### Part C — Generate and confirm the User Profile Summary

After reviewing all sources, generate a **User Profile Summary** using this structure:

**Profile / Expertise**
- Current role, company, and field
- Career arc (one sentence)
- Core expertise areas *(2–4 specific domains they can credibly speak to)*

> **Recency rule:** Prioritize the last 2–3 years. Only surface older experience if it is a founding story, a rare credential, or domain expertise that hasn't been superseded. When in doubt, leave it out.

**Voice Themes**
- Writing style and tone *(inferred from posts, About section, or any written material)*
- Recurring topics and angles they gravitate toward
- What makes their voice distinct — specific, direct, storytelling-led, data-grounded, etc.
- If no posts exist: recommend a starting voice based on career arc and field, label it clearly as a recommendation

**Unique Advantages**
- What this person has that others in similar roles typically don't — unique combination of background, skills, lived experience, or POV
- The 1–2 things they can speak to with firsthand authority that peers cannot easily replicate

---

**After generating the profile summary, ask:**

> *"Before we move forward — does this accurately capture your expertise and background? Anything to correct, add, or sharpen?*
>
> *Do the voice themes feel right? Anything missing or off?*
>
> *These two things — your expertise profile and voice — will guide every post we draft going forward."*

Wait for confirmation or corrections before proceeding.

---

## Step 2: Deep Source Input

After the profile summary is confirmed, ask for additional source material to build content from:

> *"Now let's gather the raw material for your content. The more specific and real the input, the better the posts.*
>
> *Share anything you have — even rough notes are useful:*
> - **Meeting notes or client conversations** — problems you've seen, questions you keep getting asked
> - **Case studies or project write-ups** — things you've worked on with measurable outcomes
> - **Portfolio pieces or work samples** — anything that shows your expertise in action
> - **Articles, talks, or interviews** — things you've written or said publicly
> - **Recent observations or opinions** — things you've noticed in your field lately, trends you agree or disagree with
> - **A quick brain dump** — paste rough bullets, a voice memo transcript, or just describe what's been on your mind
>
> You can also skip this and I'll work entirely from your LinkedIn profile and confirmed summary."*

Fetch, read, and classify all provided sources before proceeding.

---

## Step 3: Voice + Content Pillars

After collecting all sources, derive and present:

### Voice Profile
Synthesize all source material into a concrete voice description:
- **Tone:** (e.g., direct and confident / warm and practical / analytical with storytelling)
- **What to avoid:** styles or tones that would feel off-brand

### Content Pillars
Derive 3–4 pillars directly from the user's actual expertise and source material. Do not use generic labels. Name each pillar specifically to their domain.

For each pillar, include:
- **Pillar name** — specific to their expertise (not just "Authority" or "Proof")
- **What it covers** — the specific topics, angles, and questions this pillar answers
- **Content types** — post formats that work best for this pillar
- **Calendar share** — recommended % of posts

Use these four types as the underlying framework, but name them to the user's field:

| Type | Description | Calendar Share |
|---|---|---|
| **Thought leadership** | High-level insights, industry observations, market trends, contrarian POVs, emerging ideas | 20–30% |
| **Proof / Stories** | Real projects, client situations, decisions made, outcomes achieved — specific and data-grounded | 30–40% |
| **How-To / Expertise** | Actionable frameworks, step-by-step processes, behind-the-scenes of how they actually do their work | 30–40% |
| **Conversation / Conversion** | Discussion prompts, research questions, soft engagement hooks, community building | 10–15% |

Present the voice profile and pillars clearly, then ask:

> *"Does this feel like the right voice and content direction? Any pillar you'd remove, add, or adjust?"*

Wait for confirmation before generating sample posts.

---

## Step 4: Sample Posts

Generate **2 post drafts** — one from 2 different pillars — drawn directly from the user's source material and written in their confirmed voice.

**Rules:**
- Ground every draft in specific source material (name the source internally, don't invent)
- Match the confirmed voice — do not default to generic LinkedIn tone
- Keep concrete: real details, real numbers, real moments
- Do not over-polish — leave human texture and lived experience intact

**For each draft, include:**
- Which pillar it belongs to
- ✅ Strongest part
- ⚠️ Risk or weakness
- ✏️ Suggested edit — **then immediately apply it** and show the revised version below the critique

**After presenting both drafts, ask for feedback one question at a time:**

1. First ask: *"Does the voice sound like you?"* — wait for response
2. Then ask: *"Are the content pillars covering the right topics?"* — wait for response
3. Then ask: *"Anything about the post structure — length, format, or how the CTA lands — you'd change?"* — wait for response

Do not ask all three at once. Each answer may change what you ask next.

---

## Step 5: Finalize

Based on user feedback on the sample posts:

1. **Revise voice** — update tone, structure, or signature moves if needed
2. **Revise pillars** — rename, reweight, or replace any that didn't resonate
3. **Confirm the approach** — summarize the finalized voice + pillars in one clean block
4. **Proceed to monthly calendar** — ask if they want to build it now or draft more posts first

Save the finalized profile, voice, and pillars to memory before continuing.

---

## Monthly Calendar (after finalization)

**One lightweight refresh question per month:**
> *"Anything new this month to build content around?"*

Options *(multi-select)*:
- New project or client work
- Recent observation or industry moment
- Talk, article, or interview
- Something I've been thinking about
- Nothing new — keep going
- Other: ___

**Monthly structure: 4 weeks × 3–4 posts**

Weight posts by pillar calendar share. Default mix per week:
- 1 Thought leadership post
- 1–2 Proof / Story posts
- 1 How-To post
- 1 Conversation post (every other week)

---

## Post Drafting Rules

Apply these to every post, every time:

- ☑ Grounded in real source material — not invented
- ☑ Specific — names, numbers, moments, real details
- ☑ Voice-matched — sounds like the user, not generic LinkedIn
- ☑ No over-polishing — keep human texture and lived experience
- ☑ Ends with a clear purpose — a question, an insight to sit with, or a soft invitation
- ☑ Critique included — strongest part, risk, and one suggested edit

---

## Memory Integration

After completing Steps 1–5 for a new user:
1. Save: role, field, expertise areas, voice profile, content pillars, finalized approach
2. At the start of future sessions: load profile and skip to content or calendar
3. Update: whenever user shares new source material, wins, or voice corrections

---

## Output Templates

Load and apply the matching template from [`references/templates.md`](references/templates.md) for all deliverables.

Template index:
- **User Profile Summary** → `## User Profile Summary`
- **Voice + Content Pillars** → `## Voice + Content Pillars`
- **Post Drafts** → `## Post Drafts`
- **Monthly Content Calendar** → `## Monthly Content Calendar`

---

## Notes for This Installation

- **LinkedIn via Chrome:** Use Claude in Chrome to navigate to the user's LinkedIn profile in their logged-in browser. List connected browsers → select active → get tab context → navigate → extract page text.
- **JS-rendered portfolio sites:** If WebFetch returns only a title/shell, try navigating via Chrome. If still blocked, ask the user to paste the relevant content directly.
- **Google Drive / Notion:** Not directly accessible via API. Ask the user to paste content or share a public link for WebFetch.

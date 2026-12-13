---
name: design-first-cut
description: Turn a product spec (user stories, acceptance criteria, an HTML wireframe, handoff notes) into a first-cut UI built with an existing design system, without the usual agent habits of reaching for whatever components exist, turning requirements into on-screen text, adding charts nobody needs, and patching designs until they feel overworked. Use this whenever you're designing or revising a screen, page, flow or feature UI from a spec, PRD, ticket, wireframe or design system, in a software factory, spec-driven pipeline or local codebase, even if the user just says "build the UI for this spec" or "make this match the design system".
---

# Design first cut

A spec tells you *what* must be true. A wireframe is a human's first guess at *how*. A design system is a pantry, not a menu. Your job is to cook what this dish needs. Don't serve whatever is on the shelf.

Agents doing this work tend to fail in four ways:

1. **Starting from the parts list.** You pick components first and squeeze the problem into them, so you never explore the pattern the screen actually needs.
2. **Reading requirements as orders.** "Bill needs to see XYZ" becomes a loud XYZ label, a paragraph restating the requirement, or a chart where none belongs.
3. **Patching.** Each revision adds a layer where the problem showed up, until the screen feels overworked.
4. **Forgetting.** Corrections live in chat and get lost, so the same mistake comes back next session.

The steps below counter each one. Work through them in order. Steps 1 and 2 happen before you open the design system.

## 1. Read for the job, not the order

Rewrite every requirement as a job: **who** is trying to do **what**, **when**, and **what they do next**.

> "Bill needs to see XYZ" → "Bill is trying to confirm nothing is broken before his 9am executive risk meeting. If XYZ is fine, he moves on. If not, he needs to know where to look."

Often the job is served by a *signal* ("all clear", "2 need attention"), not by showing the raw thing. If you can't work out the job from the spec, wireframe or handoff notes, write it down as an open question. Don't fill the gap with UI.

## 2. Decide where the complexity goes (Tesler's Law)

Complexity can't be removed, only moved. For this screen:

- List the decisions the user makes here, and rank them. The screen exists to make the top one obvious.
- For each piece of complexity, decide: does the **system** absorb it (defaults, computed states, sensible grouping), or does the **user** have to handle it? Push it to the system unless the user needs control or accountability.
- Sort content into **primary** (always visible, drives the top decision), **secondary** (visible, quieter) and **on demand** (behind disclosure, a drill-down or hover).

## 3. Compose first, then go to the pantry

Sketch the hierarchy and grouping from steps 1–2, then map it to the design system. Take the existing page compositions as references, not templates.

- If a component fits the job, use it. Consistency is worth a lot.
- If nothing fits, don't force the closest component. Propose the pattern the job needs, build it from tokens and primitives, and flag it as a **new pattern that needs a team decision**. Breaking the rules is sometimes right, and a human should make that call.

## 4. Make every element earn its place

Before you hand over, remove or rework anything that fails these checks:

- **No requirement-as-copy.** Text that describes what the screen should do ("This section shows the user their…") means the structure isn't doing its job. Fix the structure.
- **No decorative data viz.** Use a chart only when the job involves comparing, trends over time or distribution, *and* a number or status alone wouldn't answer it.
- **Not everything is loud.** If more than one or two things shout, nothing does. Let the hierarchy from step 2 decide what's emphasised.
- **Pacing.** Group related things, give the groups room to breathe, and don't stack sections of equal weight.

## 5. Beat the wireframe

Compare your cut with the spec's wireframe on three things: **hierarchy**, **grouping and pacing**, and **an obvious purpose**. If the wireframe wins on any of them, take its structure and say why. If yours wins, say why. Shipping something worse than the grey boxes is not an option.

## Revisions: redesign, don't patch

Treat each piece of feedback as if it had been a requirement from day one.

- Work out what the feedback changes in the jobs (step 1) or the complexity split (step 2), then update the whole screen to match. A change in one place means changing it everywhere it matters.
- After about three rounds of edits, stop stacking. Rewrite the brief with everything you've learned and regenerate from it. The first prompt is often the best one, so make it better instead of piling on corrections.

## Make corrections stick

When the designer corrects you ("this doesn't achieve X", "do it like this"), they shouldn't have to say it twice. Add a one-line rule and the reason behind it to the project's design decisions file (`design-decisions.md` at the repo root, or wherever the project already keeps this):

```
- Status before detail on triage screens. Analysts decide "act or ignore" first. (from: alerts list review)
```

Read that file before step 1 every time. Keep it short and merge duplicates. It's the start of a design system that explains *why*, not just *what*.

## When users are accountable for what the UI says

In domains like security, finance, health and legal, the person using the product puts their name on its output. For these products:

- Show system status. Make it visible what ran, what's checked and what's still pending.
- Separate fact from AI-generated summary, and show where each claim came from.
- Never overstate certainty. Calm, accurate and complete beats alarming.

## What to hand over

Along with the UI, give a short rationale the designer can review in under a minute:

```
Jobs:            1–3 lines
Top decision:    what this screen makes obvious
Complexity:      what the system absorbs / what the user still handles
New patterns:    anything outside the design system, needing a team decision
Vs wireframe:    where you kept or departed from it, and why
Open questions:  gaps in the spec you didn't fill with UI
```

Be brief. No preamble, no praise for the spec, no restating the requirements.

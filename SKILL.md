---
name: suggest-designs
description: |
  Generate multiple distinct design variations for a UI/component task and
  present them through an interactive picker so the user can compare,
  fine-tune, and lock in the one they prefer. Triggers when the user asks for
  design options, variations, alternatives, or "show me a few designs". The
  number of variations is dynamic — accept a count from the user (e.g.
  "suggest 4 designs", "give me 6 variations") and default to 4 when no
  count is specified. Always renders inputs/sliders for picking and a
  copy-to-clipboard action so the chosen variant is signalled back to the
  assistant.
allowed-tools:
  - Read
  - Write
  - Edit
  - Bash
  - Glob
  - Grep
  - Skill
  - AskUserQuestion
---

# suggest-designs

Generate N visually distinct, production-quality design variations for the user's request, render them side-by-side with interactive controls, and let the user pick a winner via a copy-to-clipboard action that tells the assistant which variation to commit to.

## When this skill applies

Trigger on any of:

- "suggest N designs", "give me N variations", "show me a few options", "design alternatives"
- The user is exploring direction for a component, page, hero, dashboard, landing, or any UI surface
- The user wants to A/B compare aesthetic options before committing

If the user does not pick a number, default to **4** variations. If they say a number ("give me 6", "just 3", "10 options"), use that exact count. Treat the count as a runtime variable, not a constant.

## Required companion skills

This skill is a wrapper. Before generating any design, invoke the following skills in this order and apply their guidance to every variation you produce:

1. `frontend-design` — sets the production-grade aesthetic floor; bans generic AI looks
2. `ui-ux-pro-max` — selects style, palette, typography, layout patterns
3. `make-interfaces-feel-better` — applies polish: micro-interactions, optical alignment, shadows, motion

If any of these skills are unavailable in the current session, proceed with the same principles inline but tell the user which skill was missing.

## Output contract

For every invocation, produce a single self-contained HTML file at a path the user can open in a browser. The file must contain:

### 1. The N variations

- Each variation is **visually distinct** — different layout, palette, typography pairing, or interaction pattern. Do not produce N reskins of the same idea.
- Label them `Design 1`, `Design 2`, … `Design N` with a one-line aesthetic descriptor (e.g. "Editorial / warm monochrome", "Brutalist grid / mono type").
- Render them stacked or in a responsive grid so the user can scroll through and compare.

### 2. The picker controls

At the top of the file, include a sticky control bar with:

- **A range slider** (`<input type="range" min="1" max="N">`) that scrolls/highlights the active design as the user drags
- **A number input** mirroring the slider for keyboard users
- **N radio buttons or chips** as a quick selector
- **Live preview indicator** showing which design is currently selected
- Optional per-variation **tweak sliders** when relevant (spacing scale, radius, contrast) so the user can nudge before committing

### 3. The copy-to-clipboard action

A prominent **"Lock in Design X"** button that:

- Writes a structured token to the clipboard in this exact format:

  ```
  SUGGEST_DESIGNS_PICK: design=<N> label="<aesthetic descriptor>" tweaks={<any slider values>}
  ```

- Shows a confirmation toast ("Copied — paste into chat to confirm")
- Updates the document title to `[Picked: Design N]` so the choice is visible if the user tabs back

Tell the user explicitly: **"Paste the copied token back into chat and I'll commit to that direction."** When the assistant later sees a message starting with `SUGGEST_DESIGNS_PICK:`, parse it and treat the named design as the locked direction for all follow-up work — discard the others.

## Generation rules

- **Distinctness is the primary quality bar.** Four variations that all look like SaaS landing pages is a failure. Push range across: editorial vs utilitarian, dense vs spacious, mono vs chromatic, flat vs textured, type-led vs image-led.
- **Production-grade, not sketches.** Real type scales, real spacing, real content (no Lorem Ipsum unless the user asked for it), real interaction states.
- **No comment clutter.** The HTML is for picking, not teaching. Skip explanatory comments inside variations.
- **Respect any constraints the user gave** (brand color, framework, dark mode, etc.) across every variation; vary everything else.
- **Match the surface.** If the user asked for a button, all N are buttons. If a hero, all N are heroes. Do not silently expand scope.

## Workflow

1. Parse the user request: surface (button / hero / dashboard / etc.), count N (default 4), constraints.
2. **Soft grill check** — if the user did not specify a style direction, run the soft grill (see below) before generating anything.
3. Invoke `frontend-design`, `ui-ux-pro-max`, `make-interfaces-feel-better` for guidance on each variation's direction.
4. Pick N distinct aesthetic vectors before writing any code. Name them.
5. Write a single HTML file with the control bar, the N variations, and the lock-in button.
6. Open or print the path so the user can view it.
7. Tell the user: how many designs you produced, the descriptor of each, and the exact instruction to paste the clipboard token back when they have picked.
8. When the user pastes a `SUGGEST_DESIGNS_PICK:` token, acknowledge the choice and proceed using only that direction for the actual implementation.

## Soft grill (style not specified)

If the user did **not** name a style, mood, brand, or reference (no "make it brutalist", "match X site", "warm editorial", "dark dashboard", attached image, etc.), pause before generating and run a **soft grill**. This is the lightweight cousin of `/grill-me` — focused, capped, optimized to unblock generation, not to interview to exhaustion.

Rules for the soft grill:

- **Ask in one batch, not a back-and-forth.** Send all questions at once so the user can answer in a single reply. Use the `AskUserQuestion` tool when appropriate.
- **Cap at 3 questions.** If you would ask a 4th, drop it and infer instead.
- **Each question must change the design output.** Skip anything that wouldn't actually move the variations apart. No "what's your goal" filler.
- **Offer concrete options, not open prompts.** Multiple choice with 3–5 named directions beats "what vibe?". Always include an "I don't know — surprise me / show range" option that licences you to pick maximally distinct vectors.
- **Don't grill twice in one session for the same surface.** If the user already gave you direction earlier, use it.

Default question set (adapt to the surface):

1. **Mood / aesthetic** — pick from a short list of named vectors relevant to the surface (e.g. for a landing: editorial-minimal, brutalist-utility, warm-claymorph, dark-tech, playful-bento) or "show range".
2. **Tone / density** — spacious & calm, dense & information-rich, or mixed.
3. **Constraints I should respect** — brand color, framework, dark mode, must-have content blocks, references to match. Free-text, optional.

If the user picks "show range" or skips: proceed with maximum aesthetic spread across the N variations. Do not re-ask.

If the user gave direction implicitly through context (existing repo style, attached screenshot, previous picked design in this session): skip the grill and proceed.

## What NOT to do

- Do not produce fewer than the requested count, or pad to a higher count.
- Do not skip the slider/picker UI — the interactive selection is the point.
- Do not skip the clipboard token — the assistant has no other reliable way to know which one was picked.
- Do not start implementing the real component until the user has locked a pick (unless they explicitly say "just go with #2").
- Do not mix the variations into one Frankenstein design when the user picks one. Commit to the picked direction.

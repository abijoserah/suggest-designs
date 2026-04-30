# suggest-designs

A Claude Code skill that generates N visually distinct design variations for any UI task and presents them in an interactive picker so you can compare, fine-tune, and lock in the one you prefer.

Stop getting four versions of the same generic SaaS layout. Get four genuinely different aesthetic directions.

## What it does

- Generates N variations (default: 4) across distinct aesthetic vectors: editorial, brutalist, dense, spacious, mono, chromatic, flat, textured.
- Renders them all in a single self-contained HTML file with a sticky control bar.
- Picker UI: range slider, number input, radio chips, and optional per-variation tweak sliders.
- "Lock in Design X" button copies a structured token to your clipboard.
- Paste the token back into chat. The agent commits to that direction and discards the rest.

## Install

```bash
git clone https://github.com/abijoserah/suggest-designs ~/.claude/skills/suggest-designs
```

Restart Claude Code. The skill auto-loads.

## Use it

Just ask:

- "suggest 4 designs for a pricing page"
- "give me 6 variations of this hero"
- "show me a few options for the dashboard sidebar"

If you don't specify a style, it runs a soft grill (max 3 questions) so the variations actually move apart.

## Companion skills

This skill wraps three others for the design floor:

- `frontend-design`
- `ui-ux-pro-max`
- `make-interfaces-feel-better`

If they're missing in your session, it falls back to the same principles inline.

## License

MIT

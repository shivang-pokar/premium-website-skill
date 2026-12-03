# premium-website

A Claude Code skill that builds an Awwwards-level, premium, one-page website for any business (cafe, salon, gym, clinic, studio, shop, restaurant, agency, portfolio) in plain HTML, CSS and vanilla JavaScript. No React, no build step, free tools only.

## What it does

1. Checks that its two helper skills are installed and offers to install any that are missing.
2. Asks a short brief with clickable answers.
3. Researches real customers and writes the copy in their words.
4. Sets a design direction with `ui-ux-pro-max` and Anthropic's `frontend-design`.
5. Finds free Unsplash photos, checks and processes them.
6. Rebuilds any pasted 21st.dev / React / GSAP component in plain JS.
7. Builds the site with quiet motion, one interactive moment, and an honest form (WhatsApp, email or a form service).
8. Tests it on desktop and phone, runs a copy check and an "Awwwards jury" score.
9. Writes a `README.md` for the business owner.

## Install

```bash
git clone https://github.com/shivang-pokar/premium-website-skill.git ~/.claude/skills/premium-website
```

Helper skills (the skill offers to install these itself if they are missing):
- `ui-ux-pro-max`: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
- `frontend-design`: https://github.com/anthropics/skills

## Use

```
/premium-website Make a website for "Glow Studio", a nail and lash salon in Surat, for Gen Z.
```

You can paste a 21st.dev component under the brief, and the skill will rebuild it in plain JS.

## Files

- `SKILL.md`: the workflow.
- `references/design-rules.md`: direction, colour, type, banned looks, copy rules.
- `references/motion-and-quality.md`: motion system, interactive moment, accessibility and performance.
- `references/porting-components.md`: React / Tailwind / GSAP to vanilla JS.
- `references/assets.md`: free photos and processing.
- `references/self-test.md`: checklist and Playwright script.
- `references/handoff.md`: the owner's README template.

## License

MIT. See `LICENSE`. The helper skills `ui-ux-pro-max` and `frontend-design` are separate projects with their own licenses.

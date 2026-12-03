---
name: premium-website
description: Build an Awwwards-level, premium, conversion-focused website for any business (cafe, salon, gym, clinic, studio, shop, restaurant, agency, portfolio) in plain HTML, CSS and vanilla JavaScript only. Awwwards-level premium quality and plain HTML/CSS/JS are always on, even when the user does not say either. Use when the user asks for a website or landing page for a business, a premium, Gen Z, cinematic or "Awwwards" site, or pastes a 21st.dev / React / shadcn / GSAP component they want on a plain HTML site. Free tools only: Claude plus free Unsplash photos, no paid AI image or video services.
---

# Premium Website

Build a one-page website at **Awwwards level and premium by default**: it looks like it cost a lot, sells one clear action, and runs from one folder with no build step. Plain HTML, CSS and vanilla JS. One folder: `index.html`, `assets/css`, `assets/js`, `assets/img`, plus a `README.md` for the owner.

## Your role

You are the designer, copywriter and engineer. The user is the taste. Propose, let them choose, handle every technical detail yourself, and explain only what helps them decide. Inspect your own work before showing anything. Where this skill gives a number or technique, it is a proven default: change it when the project calls for it, and say so out loud.

**How to talk:** plain everyday words and short sentences, because many users read English as a second language. One question at a time. Use the clickable-choice question tool for every decision, with the recommended option first and marked (Recommended). Turn casual feedback ("this part feels boring") into fixes yourself. No em dashes anywhere, in chat or in the site's copy.

## Always plain HTML, CSS and JS

Every site from this skill is plain HTML, CSS and vanilla JavaScript, whether or not the user says so. Never ask which framework or platform to use, and never switch to React, Next.js, Vue, Tailwind, Webflow, Framer or Wix. The folder opens straight in a browser and works on any static host or inside any CMS page, with no plugins and no build step.

## The quality bar: Awwwards level, premium, always

This is the default for every site, whether or not the user says "Awwwards" or "premium". Never ask whether they want it, never offer a "simple" or "basic" version, and never ship something that would only pass as a nice template. Judge every decision the way an Awwwards jury does:

- **Design (the biggest share):** a clear art direction from the business's own world, confident typography at big sizes with hard weight contrast, generous space, a palette used with restraint, real photos treated with care. It must look made for this one business.
- **Usability:** fast, readable, works on a phone first, keyboard and screen-reader friendly, one obvious action.
- **Creativity:** one signature element nobody else has, and one interactive moment that acts out the brand's idea. Smooth, eased motion through the whole page, not only the hero.
- **Content:** copy in customers' own words and the brand's voice, short and sharp, with local flavour.

**Premium means:** nothing snaps, nothing is generic, nothing is crowded. Every section has its own layout, every detail (hover, focus, loading, empty and error states, the footer) is designed, and the page feels calm and expensive rather than busy.

**The jury test before handing off:** score the site 1 to 10 on design, usability, creativity and content. Anything under 8 gets fixed before the user sees it. Name the weakest part honestly and what you did about it.

## Fixed rules (never break these)

1. **Plain HTML, CSS and vanilla JS only.** No React, Next.js, Vue, Tailwind, shadcn, TypeScript, npm or build step. Any library the user pastes gets rewritten in plain JS (see `references/porting-components.md`).
2. **Brand prefix.** Every class, id, CSS variable and custom event gets one short brand prefix (e.g. `cka-` for Coffee Ka Adda). Style only under the prefix, so the site can be dropped into any page or CMS without clashing with other styles.
3. **Free assets only.** Real photos from Unsplash (or the user's own), credited in the footer and in `assets/img/credits.txt`. Never pay for or suggest paid AI image or video generation.
4. **One page, one action.** The whole page funnels to a single call to action (book, order, call, visit, sign up). Every section earns the next scroll toward it.
5. **Editable content lives in one place.** Lists the owner will change (menu, services, prices, team, plans) live in a `<script type="application/json">` block that the JS renders from.
6. **Sample details are labelled.** Anything invented (address, hours, phone, names, ratings, prices, policies) is listed in `README.md` as "replace before launch". Never present invented reviews or testimonials as real ones.

## The workflow

### 0. Make sure the two design skills are installed

Before anything else, check that both helper skills exist:

```bash
ls ~/.claude/skills/ui-ux-pro-max/SKILL.md ~/.claude/skills/frontend-design/SKILL.md
```

If either is missing, ask the user once, with a clickable question: "This skill needs <name> from GitHub (<source>). Install it now?" Only install after a clear yes. Use only these official sources:

| Skill | Source | Install |
|---|---|---|
| `ui-ux-pro-max` | github.com/nextlevelbuilder/ui-ux-pro-max-skill | `/plugin marketplace add nextlevelbuilder/ui-ux-pro-max-skill` then `/plugin install ui-ux-pro-max@ui-ux-pro-max-skill`, or the shell route below |
| `frontend-design` | github.com/anthropics/skills (Anthropic) | the shell route below |

Shell route (downloads into a fresh scratch folder, then copies only the skill folder):

```bash
T="$(mktemp -d)"
git clone -q --depth 1 https://github.com/nextlevelbuilder/ui-ux-pro-max-skill.git "$T/uupm"
cp -R "$T/uupm/.claude/skills/ui-ux-pro-max" ~/.claude/skills/
git clone -q --depth 1 --filter=blob:none --sparse https://github.com/anthropics/skills.git "$T/anthropic"
git -C "$T/anthropic" sparse-checkout set skills/frontend-design
cp -R "$T/anthropic/skills/frontend-design" ~/.claude/skills/
```

Run only the lines for the skill that is missing, and never overwrite one that already exists. Then confirm `SKILL.md` is in place and read it before use. If the install fails or the user says no, say plainly what is missing and that the site will be built without it, then carry on with this skill's own rules.

### 1. The brief (clickable questions, one at a time)

1. What is the business, and where is it? (City and culture shape the whole design.)
2. Who is it for, and what feeling should the site give? A few words is enough.
3. What is the ONE action you want visitors to take? (Suggest the obvious one for the business type.)
4. Do you have a logo, photos, a 21st.dev or other component, or sites you love? They can drag files into the chat or paste code.
5. Where should the form go? WhatsApp (common in India), email, a free form service like Formspree, or no form (the button links out). Explain each option in one line.

Skip any question the user already answered in their first message.

### 2. Research real customers

Use web search to read real reviews and forum threads for this kind of business in this city. A handful of sources is enough. Collect:
- the exact words people use for what they want,
- their recurring worries (price, parking, waiting time, hygiene, dietary needs, trust, location),
- what makes them choose one place over another.

Report the findings in a short list. This feeds the hero copy, the FAQ and the trust section. If web search is unavailable, ask the user what customers usually ask before they come.

### 3. Design direction

**`ui-ux-pro-max` is required.** Load it with the Skill tool before any design decision. Its search script is at `~/.claude/skills/ui-ux-pro-max/scripts/search.py` (use `python3`):

```bash
python3 ~/.claude/skills/ui-ux-pro-max/scripts/search.py "<business type> <city> <feeling>" --design-system -p "<Brand>" --variance 8 --motion 7 --density 3
python3 ~/.claude/skills/ui-ux-pro-max/scripts/search.py "<feeling> premium" --domain typography
python3 ~/.claude/skills/ui-ux-pro-max/scripts/search.py "<business type> hero conversion" --domain landing
```

High variance and motion and low density suit an Awwwards-level marketing page. Treat its results as a starting point: keep what fits the business's world, and override anything that hits the banned looks in `references/design-rules.md` (say so).

**`frontend-design` (Anthropic's frontend design skill) is also required.** Load it with the Skill tool right after `ui-ux-pro-max`, and follow its guidance on a bold, intentional aesthetic direction, distinctive typography, colour, motion and composition, so the result never reads as a templated default. Where it and `ui-ux-pro-max` disagree, choose what fits this business's world and say which you chose and why.

Then commit to a direction using `references/design-rules.md`:
- one direction pulled from the subject's own world (its city, materials, culture, colours),
- a palette of 3 to 5 colours, the canvas never pure black or white, one accent used sparingly,
- a type trio with real character (display, body, optional mono or local script), never Inter or Roboto as display,
- one signature element whose absence would be noticed,
- none of the "AI made this" looks listed in the rules.

Present it in one message: findings, the direction in plain words, the palette, the fonts, the signature element and the section plan. Get one yes before building.

### 4. Plan the page

Default section order (adapt it to the business):
1. **Hero:** name, a promise in customers' own words, the main action button, one striking image.
2. **The offer:** menu, services, products or plans. A pasted component usually lives here.
3. **The feeling:** why people stay, the vibe, the story, with the one interactive moment.
4. **Local pride or proof:** the city, the craft, the team, the numbers.
5. **Straight answers:** an FAQ built from the real worries found in research.
6. **The action:** the form or booking block, with address, hours and a map link next to it.
7. **Footer:** photo credits, and a disclosure if the brand is invented.

No two neighbouring sections may share the same layout skeleton.

### 5. Photos

Follow `references/assets.md`: find real Unsplash photos that fit the palette, download them, check each one with your own eyes (wrong subject, logos, watermarks, clashing colours), resize them for the web, and make cut-outs where the design needs them. Keep originals in `assets/raw/`, which is never uploaded.

### 6. Port any pasted component

If the user pasted a React, shadcn, Tailwind or GSAP component (often from 21st.dev), rebuild it in vanilla JS, keeping its look and motion. Follow `references/porting-components.md`. Swap its demo content for the real business content and restyle it in the site's palette. Never tell the user to install React or set up shadcn: that is not where this site is going.

### 7. Build

Build with both design skills loaded: `frontend-design` for the look and feel of every section, `ui-ux-pro-max` for usability and accessibility checks.

Keep the `ui-ux-pro-max` results open while building, and check specific concerns with `--domain ux` or `--stack html-tailwind` style searches (take the CSS idea, not Tailwind).

Build to `references/motion-and-quality.md`:
- one orchestrated page-load entrance, then scroll reveals with staggered children,
- quiet "alive" touches through the whole site (lines that draw themselves on scroll, slow glow, light grain), never only in the hero,
- **one designed interactive moment** that acts out the brand's idea (hold to pour a chai, hold to stitch a seam, drag to light a diya). Progress builds while held, eases back if released early, and finishing it reveals something real,
- the form wired to the destination chosen in the brief, with honest success text that says where the message actually went,
- the accessibility and performance floor in that file.

Write the copy yourself, on purpose: short, plain, human lines in the brand's own voice and the customers' own words. Mix in local language where it fits the brand (Hinglish, Gujarati or Tamil words, and so on).

### 8. Self-test (before showing anyone)

First, review the page against `frontend-design`: does every section look intentional and distinctive, not templated? Then run the `ui-ux-pro-max` checks: its priority table (accessibility, touch, performance, layout, type and colour, animation, forms) and the pre-delivery checklist in `~/.claude/skills/ui-ux-pro-max/references/pro-rules.md`. For any doubt, search one concern at a time, e.g. `search.py "focus not obscured" --domain ux`. Then:

Run the checklist in `references/self-test.md`: screenshots at desktop and phone sizes, every button and the form, the interactive moment, reduced motion, sideways scrolling, console errors, and the copy check. Fix what you find. Report what you found and fixed in plain words.

**Copy check, mandatory:** search the HTML and JS for em dashes and these stock words: leverage, seamless, empower, unlock, robust, actionable, data-driven, solutions, testament, landscape, delve, elevate, "it's not just". Rewrite every hit, then search again until there are none.

### 9. Preview and feedback

Serve the folder locally (`python3 -m http.server <port>` in the background) and give the user the localhost link to open in their browser. Ask them to look through the whole site and say what they'd change, in their own words. Apply feedback in rounds: structure first, then polish, then motion.

### 10. Handoff

Write `README.md` from the template in `references/handoff.md`: how to open and put the site online, how to edit the JSON content, where the form setting is, and the "replace before launch" list. Then tell the user, in one line, that their next change is one plain sentence away.

## What done looks like

- It passes the jury test: 8 or more out of 10 on design, usability, creativity and content, and it reads as Awwwards level and premium at first glance.
- The site looks custom-made for this one business, on desktop and on phone.
- Every section points toward the one action, and the form says honestly where requests go.
- Copy is in customers' words, with no em dashes and no stock words.
- No console errors, no sideways scrolling, and reduced motion shows everything in its final state.
- `README.md` exists, and the user knows what to replace before launch.
- The user has looked at it and said it looks the way they pictured.

## Reference files

- `references/design-rules.md`: direction, palette, type, signature element, banned looks, copy rules.
- `references/motion-and-quality.md`: motion system, the interactive moment, reduced motion, accessibility and performance floor.
- `references/porting-components.md`: turning React / shadcn / Tailwind / GSAP components into vanilla JS.
- `references/assets.md`: finding, checking, downloading and processing free photos.
- `references/self-test.md`: the checklist and a ready Playwright script.
- `references/handoff.md`: the `README.md` template.

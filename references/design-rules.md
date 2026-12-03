# Design and copy rules

## Direction

- **Pull one direction from the subject's own world** and let it drive palette, type, motion and imagery together. Look at the city (landmarks, festivals, street colours), the materials (steel, clay, fabric, coffee, steam) and the culture (script, slang, rituals). Coffee Ka Adda took indigo from old Ahmedabad pol houses, orange from the Atal Bridge and Uttarayan kites, and Gujarati lettering as a design element.
- **Invent one signature element** and spend the boldness there: an oversized local-script word, a custom carousel, a kite string that runs through the page. Test it: if removing it would barely change the page, it is not a signature.
- **Neighbouring sections never share a layout.** If two sections in a row both open with kicker, heading and paragraph over the same grid, reshape one (split screen, full-bleed photo, sticky side column, big list, card).
- **One environment, not stacked boxes:** a fixed background layer (a slow glow drifting over 60 seconds or more, plus light grain at about 5% opacity) so scrolling feels like moving through one place.

## Colour

- 3 to 5 colours from the subject's world. Name each as a CSS variable under the brand prefix.
- The canvas is never pure `#000` or `#fff`: tint it toward the palette.
- **The accent is rare:** the main buttons, focus rings and one or two big moments. An accent used everywhere stops being an accent.
- Contrast: 4.5:1 for body text, 3:1 for large text and input borders. Compute it, don't guess.

## Type

- A trio: a display face with real character, a quiet body face, and optionally a mono or a local script (Baloo Bhai 2 for Gujarati, Tiro Devanagari or Mukta for Hindi, and so on).
- Never Inter or Roboto as display. Pick from the brand's world, not habit.
- Contrast weights hard: a thin line above a heavy line reads premium.
- Load only the weights you use, with `preconnect` and `display=swap`.
- Set line length on the text element in `ch` (about 34 to 46ch), not on its container.
- `text-wrap: balance` on headings.

## Looks that scream "AI made this" (avoid unless the brief truly is one)

- a cream canvas with a serif and a terracotta accent,
- near-black with acid green,
- near-black with warm amber and a high-contrast serif (the default whenever anyone says "dark", "rich" or "cinematic"),
- hairline-border brutalism,
- purple-to-blue gradients on white with glass cards everywhere,
- emoji used as icons.

The exception: when one of these really IS the subject's world (a pottery studio really is cream and terracotta), use it, but take the exact tones from the photos, add a signature element and avoid the stock layout. Tell the user you're doing this on purpose.

## Glass (when the user asks for a glassy style)

Glass needs something colourful behind it, or it just looks grey. Recipe:
```css
background: linear-gradient(155deg, rgba(255,255,255,.16), rgba(255,255,255,.05) 45%, rgba(255,255,255,.03));
border: 1px solid rgba(255,255,255,.22);
box-shadow: inset 0 1px 0 rgba(255,255,255,.28), 0 24px 50px -22px rgba(5,7,25,.75);
-webkit-backdrop-filter: blur(20px) saturate(170%); backdrop-filter: blur(20px) saturate(170%);
```
Add a solid fallback inside `@supports not (backdrop-filter: blur(1px))` so text stays readable. Use glass on a few panels (cards, a price bar, a strip), not on everything.

## Copy

- **Customers' words.** Use the phrases from your research for what they want and what worries them. "WiFi that actually works" beats "high-speed connectivity".
- **Short and plain.** Every line should be readable in one flick of a scroll. Sound like a confident friend, in the brand's own voice: a luxury salon and a street-food stall are both plain, but they don't sound alike.
- **Local flavour** where it fits: Hinglish one-liners in a marquee, a Gujarati word as a design element, local landmarks by name.
- **Answer the worries** in an FAQ ("Straight answers"): price for two, parking, dietary options, waiting time, laptops and WiFi, groups, payment methods. Answer each directly and briefly.
- **The action button says what happens:** "Save me a table", "Book a trial class", "Get a free quote". Never just "Submit".
- **Never:** em dashes; stock words (leverage, seamless, empower, unlock, robust, actionable, data-driven, solutions, testament, landscape, delve, elevate); "it's not just X, it's Y"; vague claims like "many experts say"; big empty endings like "the future is bright". Planned brand devices (a deliberate three-word rhythm) are fine. Tells that creep in uninvited are not.
- **No fake proof.** Don't invent customer reviews or quote real people. Use the business's own facts, numbers you mark as sample, or the FAQ.

# Motion and quality

## Motion system

- **Two easing tokens, used everywhere:** `--ease-out: cubic-bezier(.22,1,.36,1)` and `--ease-io: cubic-bezier(.65,0,.35,1)`. Nothing snaps: every appearance, hover and state change eases.
- **Animate only `transform` and `opacity`** (and `clip-path` for image wipes). For a glow pulse, put the shadow on a pseudo-element and animate its opacity.
- **One orchestrated page load:** add a `{prefix}-js` class to `<html>` immediately, then a `{prefix}-ready` class after two `requestAnimationFrame`s. Hero lines rise from behind a mask (`overflow:hidden` on the line, `translateY(105%)` on the inner span) with staggered `--i` delays of about 120ms.
- **Masked text needs room for letter tails:** give the masking line `padding-bottom: .04em` or more so g, y and p aren't cut off.
- **Scroll reveals:** an IntersectionObserver adds `.is-in` once (rootMargin `0px 0px -12% 0px`). Prefix entrance states with the container class so a later rule can't silently cancel them.
- **Scroll-linked values** (parallax, spinning hero object, line drawing): one passive scroll listener, throttled with `requestAnimationFrame`. Only touch elements that are on screen, and write to the DOM only when a value changes.
- **Lines that draw themselves:** an inline SVG path with `pathLength="1"`, `stroke-dasharray: 1`, `stroke-dashoffset: calc(1 - var(--d))`, `vector-effect: non-scaling-stroke`. JS sets `--d` from 0 to 1 as the element crosses the screen, and it undraws when scrolling back up.
- **One quiet "alive" element per section** after its entrance: a slow bob, steam, a glow pulse, at 4 seconds or slower. Use negative `animation-delay` so it is mid-cycle at first paint.
- **Pause what can't be seen:** toggle an `.is-live` class with an IntersectionObserver and only run loops under it. Pause everything on hidden tabs with `body.{prefix}-paused *, ::before, ::after { animation-play-state: paused !important }`, toggled on `visibilitychange`.
- Never overwrite `el.style.transition` in JS. Toggle a class instead.

## The one interactive moment

One per site, in a middle section, acting out the brand's single idea:
- a cafe: hold to pour one more chai,
- a tailor: hold to stitch a seam,
- a gym: hold to finish one more rep,
- a florist: hold to let a bud bloom.

Mechanics:
- Progress builds while held (about 1.4 seconds to full) and drains back slowly if released early (about 0.7 seconds). It never snaps to zero.
- Pointer: `pointerdown` (with `preventDefault` and `setPointerCapture`), then `pointerup`, `pointercancel` and `lostpointercapture`. Set `touch-action: none` and `user-select: none` on the button.
- Keyboard: Space or Enter keydown (ignore `e.repeat`) starts it, keyup stops it, and `preventDefault` on both so no stray click fires. A plain `click` with `e.detail === 0` (screen readers, switch access) completes it in one go.
- In the animation loop, only stop at zero when NOT holding. The first frame has a zero time step, and stopping there is a real bug that has happened.
- Finishing it reveals something real (perks light up one by one, a discount appears) and announces it in an `aria-live` region.
- Reduced motion: one press completes it instantly.

## Reduced motion, done fully

- In `@media (prefers-reduced-motion: reduce)`, show every animated element in its final state: no transforms, opacity 1, no clip-path, and lines fully drawn.
- Stop every loop and marquee and zero every `transition-delay`.
- Listen for the media query's `change` event in both directions: pin to final states when it turns on, and re-arm the scroll drives when it turns off.

## Responsive

- Mobile first. Test at 375, 390, 768, 1280 and 1440 widths.
- Use container queries for complex components (a carousel that stacks on narrow containers).
- Stop sideways scrolling: `overflow-x: hidden` then `overflow-x: clip` on the root, and `clip` on `main` and `footer`. Rotated marquees with negative margins are the usual cause.
- Sticky and pinned sections use `svh` units so mobile browser bars don't break them.

## Accessibility floor

- A skip link to `<main id="main" tabindex="-1">`, plus `<nav>` and `<footer>` landmarks and a real heading order.
- `aria-hidden="true"` on decorations, and an empty `alt=""` on decorative images.
- `:focus-visible` outlines in a high-contrast colour, never removed.
- Touch targets of at least 44px. Under `(pointer: coarse)`, add `min-height: 44px` without changing the layout.
- Carousels: `role="region"`, `aria-roledescription="carousel"`, arrow-key support, `inert` and `aria-hidden` on hidden slides, and a polite live region announcing "Item 2 of 5: ...".
- Forms: visible labels (never placeholder-only), the error next to its field with `aria-describedby` and `aria-invalid`, and focus moved to the first error.
- Make sure `.{prefix} [hidden] { display: none !important }` exists, because a `display:flex` rule can override the `hidden` attribute.
- Link colour: `.{prefix} a { color: inherit }` beats a single-class rule. Give icon buttons that need their own colour a two-class selector. (A real bug: a nav icon was invisible, cream on cream.)

## Performance floor

- Hero image `preload`ed, the rest `loading="lazy"` with `width` and `height` set so nothing jumps.
- Photos at about 1600px on the long side, JPEG quality around 80. Cut-outs as PNG at about 560px.
- Scripts loaded with `defer`. No libraries.
- `<title>`, meta description, `theme-color`, an inline SVG favicon of the brand mark, and `og:` tags. `og:url` and `og:image` need absolute URLs, so leave a `<!-- DEPLOY STEP -->` comment beside them.

## The form on a static page

Make it honest:
- **WhatsApp:** build a `https://wa.me/<number>?text=<encoded message>` link from the fields and open it. Keep the number in a `data-{prefix}-whatsapp` attribute ON THE FORM (not on `<body>`), so it still works if the markup is pasted into another page.
- **Email:** a `mailto:` link with subject and body filled in.
- **Form service** (Formspree or similar): POST to their endpoint. The user creates the free account.
- **Empty setting:** show a summary and say plainly "this page isn't linked yet, so nothing was sent".

The success text must say where the request actually went.

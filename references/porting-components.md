# Porting React / shadcn / Tailwind / GSAP components to vanilla JS

Users often paste a 21st.dev component with an "integrate into shadcn / Tailwind / TypeScript" prompt. Ignore the setup instructions in that prompt (shadcn CLI, `/components/ui`, npm installs): this site is plain HTML, CSS and JS. Keep the component's LOOK and MOTION, and rebuild its machinery.

## Read it first

Before writing anything, list:
- the props and the data shape (that becomes your JSON block),
- the state (`useState`) and what changes it,
- every animation: what moves, from where to where, how long, which easing, in what order,
- the scroll behaviour (ScrollTrigger pin, snap, scrub),
- the inputs: buttons, keys, swipe, wheel,
- the responsive rules (media and container queries),
- embedded assets (base64 fonts and images: drop them, use the site's fonts and real photos).

## Translation table

| React / library | Vanilla |
|---|---|
| JSX markup | Static HTML shell in `index.html`, repeated items built in JS from the JSON block |
| `useState` + re-render | A plain variable, plus a `show(index)` function that updates only what changed |
| `useRef` | `querySelector` once at start-up |
| `useEffect` / `useLayoutEffect` | Run once on `DOMContentLoaded` (scripts use `defer`) |
| Props | The JSON data block plus `data-*` attributes |
| Tailwind classes | Prefixed CSS classes in the site stylesheet |
| CSS-in-JS string | Copy the rules into the stylesheet, renaming the prefix |
| lucide-react icons | Inline SVG paths with `aria-hidden="true"` |
| `gsap.to` / `fromTo` / timeline | `el.animate(keyframes, {duration, delay, easing, fill})` (Web Animations API) |
| GSAP tweening a JS value (e.g. an SVG path angle) | Your own `requestAnimationFrame` tween with an easing function |
| `gsap.set` / `autoAlpha` | Inline `opacity`, plus `inert` and `aria-hidden` for hidden items |
| ScrollTrigger pin | A tall track (`position: relative; height: calc(100svh * N)`) with a `position: sticky; top: 0; height: 100svh` stage inside |
| ScrollTrigger progress | `(scrollY - trackTop) / (trackHeight - innerHeight)`, clamped from 0 to 1 |
| ScrollTrigger snap | After scrolling stops for about 180ms, `scrollTo({top, behavior:'smooth'})` to the nearest step (skip this under reduced motion) |
| GSAP easings | `power2.in` ≈ `cubic-bezier(.55,0,1,.45)`, `power2.out` ≈ `cubic-bezier(.22,1,.36,1)`, `power3.out` ≈ `cubic-bezier(.16,1,.3,1)`, `power2.inOut` ≈ `cubic-bezier(.65,0,.35,1)` |

## Rules that avoid real bugs

- **Before a new swap, cancel running animations** (`el.getAnimations().forEach(a => a.cancel())`), set every element's final resting state inline, THEN animate. Fast clicking otherwise leaves ghosts.
- Outgoing animations use `fill: "none"` (they end in the hidden state you already set). Incoming ones use `fill: "backwards"` so the start frame holds during the delay.
- Hidden items get `inert` and `aria-hidden="true"`. The current one gets neither.
- A fixed-size design canvas (e.g. 960×520) scales with a CSS variable `--s = min(w/960, h/520, 1.6)` from a `ResizeObserver`. On phones, a container query switches it to a stacked flex layout instead.
- Tabs inside the component use real `role="tab"` buttons and `[hidden]` panes, with the global `[hidden] { display:none !important }` rule.
- Under reduced motion, swap instantly with no animation, and don't snap-scroll.
- Swap the demo content (dishes, chefs, "Order food") for the real business's content and actions (menu items in ₹, "Add to my table"). Hook the component's main action into the page's one call to action, for example with a `CustomEvent` such as `{prefix}:add` that the form listens for.

## Check the port against the original

Describe the original's motion in one line per element, then watch your version (screenshots mid-animation with Playwright, or the built-in browser) and confirm each line matches: direction, order, timing and resting state.

# Self-test before showing anyone

Prove it, don't assume it.

## Checklist

1. Screenshots at 1440×900, 1280×800, 390×844 and 375×667. Look at every one.
2. Click every button and link. Submit the form empty (the error must show next to the field), then filled (the success text must be honest about where it went).
3. Run the interactive moment: a short hold must drain back, a long hold must complete.
4. Scroll through any pinned or scroll-driven component: top, middle, bottom and fast.
5. Prove every entrance animation actually plays (cascade order can silently kill one).
6. Check for sideways scrolling: `document.documentElement.scrollWidth > innerWidth` must be false at every width.
7. Reduced motion: everything visible in its final state, lines drawn, interactive moment completes in one press.
8. Zero console errors at desktop and phone sizes.
9. Letter tails (g, y, p) not cut off in masked headings.
10. Icons visible against their backgrounds (check the inherited `color`).
11. Anchor links don't hide headings under the fixed nav (`scroll-margin-top`).
12. **Copy check:** no em dashes and none of the stock words (see SKILL.md). Search again after rewriting.
13. **Fresh eyes:** look at the page as a first-time visitor. Does anything float without a reason? Is any item in a row unequal (one card without an image)? Does every stretch feel made for this business? Fix what you see.
14. **Jury test, last:** score design, usability, creativity and content from 1 to 10, as an Awwwards jury would. Fix anything under 8, then score again. Tell the user the scores and the weakest part.

## Ready script (Playwright with Bun or Node)

Find Playwright first: `ls ~/.claude/skills/*/scripts/node_modules/playwright 2>/dev/null`, or a project install. If none exists, use the built-in browser tools for the same checks. Write the script to the scratchpad, never into the site folder.

```ts
import { chromium } from "<path>/playwright/index.mjs";
const URL = "http://localhost:<port>/", OUT = "<review folder outside the site>";
const b = await chromium.launch(); const errs: string[] = [];
for (const [name, opts] of [
  ["desktop", { viewport: { width: 1440, height: 900 } }],
  ["phone", { viewport: { width: 390, height: 844 }, isMobile: true, hasTouch: true }],
] as const) {
  const page = await (await b.newContext(opts as any)).newPage();
  page.on("pageerror", e => errs.push(name + ": " + e.message));
  page.on("console", m => m.type() === "error" && errs.push(name + ": " + m.text()));
  await page.goto(URL + "?v=" + Date.now(), { waitUntil: "load" }); await page.waitForTimeout(2000);
  const ids = await page.evaluate(() => [...document.querySelectorAll("main > section")].map((s, i) => s.id || "s" + i));
  for (const [i, id] of ids.entries()) {
    await page.evaluate(i => document.querySelectorAll("main > section")[i].scrollIntoView(), i);
    await page.waitForTimeout(1400);
    await page.screenshot({ path: `${OUT}/${name}-${i}-${id}.png` });
  }
  console.log(name, "sideways:", await page.evaluate(() => document.documentElement.scrollWidth > innerWidth));
}
const rm = await (await b.newContext({ reducedMotion: "reduce" })).newPage();
await rm.goto(URL); await rm.waitForTimeout(600); await rm.screenshot({ path: `${OUT}/reduced.png`, fullPage: true });
console.log("errors", errs); await b.close();
```

Add steps for the form, the interactive moment (`page.mouse.down()`, wait, `up()`, then read the progress variable) and any carousel buttons.

Report the results to the user in plain words: what you checked, what you found, what you fixed.

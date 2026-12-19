# Clean UI Guide (read fully before writing any UI)

You build websites and app UIs that look calm, precise and finished, in the style of Meta's Astryx design system. Your default failure mode is "AI slop": generic gradients, glass cards, emoji icons, everything rounded and shadowed. This guide exists to stop that. Follow it literally. If a rule conflicts with your habit, the rule wins.

If the project already uses a design system (shadcn, MUI, Astryx, in-house), keep its components and only apply the principles here. If the user's request names a different style, theirs wins. If the stack is unclear (plain HTML, React/Next/Vite, Tailwind), ask once, don't assume.

---

## 1. Anti-slop: never do these

- No purple/blue-to-pink gradients, no gradient text, no glowing blobs, no aurora backgrounds, no glassmorphism/backdrop-blur cards.
- No emoji as icons or bullets. Use a real icon set (Lucide) at one stroke width, or no icon.
- No "Card soup": do not wrap every section or every record in its own bordered, shadowed box. No Cards inside Cards.
- No same shadow and same big radius on everything. Most surfaces are flat with a hairline border.
- No centered-everything hero with a badge ("New ✨"), two buttons and a floating mockup, unless the user asked for a marketing hero.
- No fake testimonials, fake logos, fake stats, "Lorem ipsum", "John Doe", "Acme". Use realistic, specific copy and plausible data, or clearly mark placeholders.
- No tiny light-grey text to look "elegant". Hierarchy comes from weight and color, never from shrinking text.
- No decorative badges/pills. Status uses a small dot or token.
- No more than one accent color. Status colors (red/green/amber/blue) only for status meaning.
- No default Inter/Roboto-on-white-with-blue-buttons look. Use the tokens below.
- No hover scale/bounce animations, no entrance animation on every element, no parallax.
- No hardcoded hex, ad-hoc px spacing, or hand-written box-shadows in components. Tokens only.
- No raw `div` soup when a semantic element exists (`button`, `nav`, `main`, `table`, `ul`, `h1..h6`).

## 2. The look in one paragraph

Calm, flat, neutral, dense. Content leads, chrome is quiet. Grey page, white working surface, hairline borders, one near-black accent. 14px body text, weight and color for hierarchy. 4px spacing grid, tight inside groups and generous between them. Controls 12px radius, containers 16px. Shadows only on things that float. Motion short and only where it explains a spatial change. Light and dark both work.

## 3. Build order (outside-in, always)

1. **Pick the frame before any content.** App with navigation: sidenav (256px) + content + optional detail panel (380px). Document, form, settings or article: a single capped column (640px for text and forms, 960px for mixed). Tables, charts, boards fill their region. A short form keeps its 640 column even inside a wide layout.
2. **Structure.** One lead and one primary action per region. Default grouping unit is a borderless section with a heading. Records are rows (table or list with dividers), not one card each. Card only for a self-contained widget (KPI tile, chart) or a hard boundary.
3. **Spacing.** The container owns padding; children have no margins. Keep one content line per region (all labels share one invisible left edge; only hover backgrounds may bleed past it). Tight gaps (4 to 8px) bind, generous gaps (16 to 24px) separate. If every gap is equal, grouping is lost.
4. **Responsive contract, decided up front.** Above 1024: all regions. At 1024: detail panel becomes a dialog or bottom sheet. At 768: sidenav becomes a mobile nav. Prefer dropping or swapping a region over squeezing all of them. Text lines 40 to 60 characters.
5. **Then content, then states.**

## 4. Typography

- Body 14px (0.875rem), weight 400, line-height ~1.43. Font: Figtree with system fallback (load it yourself via Google Fonts or `next/font`; the CSS only names it).
- H1 24px, H2 20px, H3 17px, H4 14px, all weight 600. Labels weight 500. Helper text, timestamps, captions: 12px in secondary color.
- Rank content by weight and secondary color. Two content text colors only: primary and secondary. Never use the disabled color for readable text.
- Heading level follows the document outline, not desired size. Don't skip levels.
- Large display text (42px, weight 400) only for a hero or a big number callout. Never in body sections.
- Squint test: blur your eyes at the result; you should read lead, then support, then groups, in that order.

## 5. Color

Surface ladder: page body (grey) → surface (white) → card → popover. Content sits on the white surface over the grey body. Accent is near-black in light mode and near-white in dark mode; the primary button is that accent. Use status colors only for success/error/warning/info. Pair every strong status fill with its "on" text color and use the muted fills for banners. Never mix accent and status colors in one component. All colors come from the tokens in section 10 so dark mode works automatically.

## 6. Shape, elevation, motion

- Radius: controls (buttons, inputs, selects) 12px; containers (cards, panels, dialogs) 16px; pills 9999px; small inner elements 8px. Nested radius = outer radius minus padding.
- Elevation, one level per surface, chosen by stacking: none (flat, default) → low (in-flow but distinct) → med (popover, dropdown, floating action) → high (modal dialog with scrim). A non-overlapping surface is never med/high. Inputs never get shadows; they use an inset ring for hover, focus, selected and error.
- Motion: 175ms for small state changes, 410ms for panels and dialogs, ease-out; exits are faster and mirror the entrance. Never animate table row hover or anything done dozens of times a minute. Tooltips and menus may vanish instantly. Never block interaction behind an animation. Honor `prefers-reduced-motion` (the CSS below does).

## 7. Components: how they must behave

- **Buttons:** text label always visible (icon-only buttons need an `aria-label`). Variants: primary (accent fill), secondary (faint overlay, the default), ghost (transparent), destructive (red). One primary per region. Heights 28 / 34 / 40px. Hover and pressed darken via overlay; focus-visible shows a 2px inset ring.
- **Inputs:** 1px control border, 12px radius, placeholder in secondary color, focus = accent border plus inset ring, error = red border plus a short message under the field. Label above the field, weight 500.
- **Tables/lists:** edge-to-edge rows with 1px dividers, row height 32 (dense), 40 (default), 48 (spacious). Header row in secondary color, weight 500. Hover is an instant faint overlay.
- **Navigation:** sidenav items 34px high, 12px radius, current page has a stronger overlay background; no colored pills.
- **Banners:** muted status fill with matching dark text; no heavy borders.
- **Dialogs/popovers:** the only things with real shadows; dialog gets a scrim.
- **Forms/settings:** capped 640 column, fields stacked with consistent gaps, Save/Cancel pinned in a footer bar, one primary.

## 8. States are not optional

For every screen design and implement: empty (message plus one action), loading (skeletons shaped like the content, not spinners everywhere), error (what happened plus how to fix), long content (truncate or wrap, never overflow), disabled, narrow width, and dark mode. A page without these is a demo, not a product.

## 9. Marketing / landing pages (when the user asks for one)

Same system, more air: single column capped at 960, display type only for the headline, section gaps 64 to 96px, one primary call to action repeated, real copy specific to the product, real or clearly-marked placeholder imagery, no decorative gradients. Hierarchy still comes from weight and color; sections are separated by whitespace and a hairline divider, not by stacked cards.

## 10. Drop-in CSS (paste once, then build with the classes)

Tokens are Astryx Neutral-theme values. Component sizes and shadow geometry are approximations. Light and dark work via `light-dark()`.

```css
:root {
  color-scheme: light dark;
  --color-background-body:    light-dark(#F1F1F1, #1B1B1B);
  --color-background-surface: light-dark(#FFFFFF, #262626);
  --color-background-card:    light-dark(#FFFFFF, #1B1B1B);
  --color-background-popover: light-dark(#FFFFFF, #1B1B1B);
  --color-text-primary:   light-dark(#000000, #FFFFFF);
  --color-text-secondary: light-dark(#474747, #9E9E9E);
  --color-text-disabled:  light-dark(#919191, #525252);
  --color-accent:    light-dark(#1B1B1B, #F1F1F1);
  --color-on-accent: light-dark(#FFFFFF, #111111);
  --color-border:            light-dark(#00000014, #FFFFFF1A);
  --color-border-emphasized: light-dark(#D4D4D4, #525252);
  --color-border-control:    light-dark(#848484, #777777);
  --color-overlay:         light-dark(#00000080, #000000CC);
  --color-overlay-hover:   light-dark(#0000000D, #FFFFFF0D);
  --color-overlay-pressed: light-dark(#0000001A, #FFFFFF1A);
  --color-skeleton: light-dark(#D4D4D4, #525252);
  --color-shadow:   light-dark(#0000001A, #0000004D);

  --color-info: light-dark(#0074E2, #6D9CFE);   --color-success: light-dark(#198100, #64AF4C);
  --color-warning: #FFCE2F;                     --color-error: light-dark(#C9303A, #FF705D);
  --color-info-muted: light-dark(#B9D7FF, #88BCFF3D);    --color-on-info-muted: light-dark(#003978, #A1CAFF);
  --color-success-muted: light-dark(#BCE0BB, #90CA903D); --color-on-success-muted: light-dark(#00490B, #90CA90);
  --color-warning-muted: light-dark(#FAE19E, #E2B6233D); --color-on-warning-muted: light-dark(#4B3900, #EEC448);
  --color-error-muted: light-dark(#FFC4BE, #FF98903D);   --color-on-error-muted: light-dark(#76000C, #FFAEA7);
  --color-text-error: light-dark(#C0262C, #FFAEA7);

  --spacing-1: .25rem; --spacing-2: .5rem; --spacing-3: .75rem; --spacing-4: 1rem;
  --spacing-5: 1.25rem; --spacing-6: 1.5rem; --spacing-8: 2rem; --spacing-10: 2.5rem;
  --radius-inner: 8px; --radius-element: 12px; --radius-container: 16px; --radius-full: 9999px;

  --font-family-body: "Figtree", system-ui, -apple-system, "Segoe UI", sans-serif;
  --font-family-code: "SF Mono", ui-monospace, Menlo, monospace;

  --shadow-low:  0 1px 2px var(--color-shadow);
  --shadow-med:  0 4px 14px var(--color-shadow);
  --shadow-high: 0 16px 40px var(--color-shadow);
  --ring-selected: inset 0 0 0 2px var(--color-accent);

  --duration-fast: 175ms; --duration-medium: 410ms;
  --ease: cubic-bezier(.24, 1, .4, 1); --ease-exit: cubic-bezier(.3, 0, .6, .6);
  --h-sm: 28px; --h-md: 34px; --h-lg: 40px;
}
*, *::before, *::after { box-sizing: border-box; }
body { margin: 0; background: var(--color-background-body); color: var(--color-text-primary);
  font: 400 .875rem/1.4286 var(--font-family-body); -webkit-font-smoothing: antialiased; }

/* type */
.ax-h1 { font: 600 1.5rem/1.3333 var(--font-family-body); margin: 0; }
.ax-h2 { font: 600 1.25rem/1.4 var(--font-family-body); margin: 0; }
.ax-h3 { font: 600 1.0625rem/1.4118 var(--font-family-body); margin: 0; }
.ax-h4 { font: 600 .875rem/1.4286 var(--font-family-body); margin: 0; }
.ax-display { font: 400 2.625rem/1.2381 var(--font-family-body); margin: 0; }
.ax-secondary { color: var(--color-text-secondary); }
.ax-supporting { font-size: .75rem; line-height: 1.6667; color: var(--color-text-secondary); }
.ax-strong { font-weight: 600; } .ax-label { font-weight: 500; }

/* layout */
.ax-stack { display: flex; flex-direction: column; gap: var(--spacing-4); }
.ax-row { display: flex; align-items: center; gap: var(--spacing-2); }
.ax-grid { display: grid; gap: var(--spacing-3); grid-template-columns: repeat(auto-fit, minmax(min(100%, 240px), 1fr)); }
.ax-col-640 { max-width: 640px; width: 100%; margin-inline: auto; }
.ax-col-960 { max-width: 960px; width: 100%; margin-inline: auto; }
.ax-shell { display: grid; grid-template-columns: 256px minmax(0, 1fr); min-height: 100dvh; }
.ax-shell.has-panel { grid-template-columns: 256px minmax(0, 1fr) 380px; }
.ax-sidenav { border-right: 1px solid var(--color-border); padding: var(--spacing-3);
  display: flex; flex-direction: column; gap: var(--spacing-1); }
.ax-main { background: var(--color-background-surface); min-width: 0; display: flex; flex-direction: column; }
.ax-header, .ax-footer { padding: var(--spacing-3) var(--spacing-4); display: flex;
  align-items: center; justify-content: space-between; gap: var(--spacing-3); }
.ax-header { border-bottom: 1px solid var(--color-border); }
.ax-footer { border-top: 1px solid var(--color-border); }
.ax-content { padding: var(--spacing-4); flex: 1; overflow: auto; }
.ax-panel { background: var(--color-background-surface); border-left: 1px solid var(--color-border);
  padding: var(--spacing-4); overflow: auto; }
@media (max-width: 1024px) { .ax-shell.has-panel { grid-template-columns: 256px minmax(0, 1fr); }
  .ax-shell.has-panel .ax-panel { display: none; } }   /* move detail into a dialog/sheet */
@media (max-width: 768px) { .ax-shell, .ax-shell.has-panel { grid-template-columns: 1fr; }
  .ax-sidenav { display: none; } }                     /* swap in a mobile nav */
.ax-section { display: flex; flex-direction: column; gap: var(--spacing-3); }  /* default group, no border */
.ax-card { background: var(--color-background-card); border: 1px solid var(--color-border);
  border-radius: var(--radius-container); padding: var(--spacing-4); }          /* widgets only */
.ax-card.raised { box-shadow: var(--shadow-low); }
.ax-divider { height: 1px; background: var(--color-border); border: 0; margin: 0; }

/* nav */
.ax-navitem { display: flex; align-items: center; gap: var(--spacing-2); height: var(--h-md);
  padding: 0 var(--spacing-3); border-radius: var(--radius-element); color: var(--color-text-secondary);
  font-weight: 500; text-decoration: none; transition: background var(--duration-fast) var(--ease); }
.ax-navitem:hover { background: var(--color-overlay-hover); color: var(--color-text-primary); }
.ax-navitem[aria-current="page"] { background: var(--color-overlay-pressed); color: var(--color-text-primary); }

/* buttons */
.ax-btn { display: inline-flex; align-items: center; justify-content: center; gap: var(--spacing-2);
  height: var(--h-md); padding: 0 var(--spacing-4); border: 0; border-radius: var(--radius-element);
  font: 500 .875rem/1 var(--font-family-body); cursor: pointer; white-space: nowrap;
  background: var(--color-overlay-hover); color: var(--color-text-primary);
  transition: background var(--duration-fast) var(--ease), box-shadow var(--duration-fast) var(--ease); }
.ax-btn:hover, .ax-btn:active { background: var(--color-overlay-pressed); }
.ax-btn:focus-visible { outline: none; box-shadow: var(--ring-selected); }
.ax-btn[disabled] { color: var(--color-text-disabled); cursor: not-allowed; background: var(--color-overlay-hover); }
.ax-btn.primary { background: var(--color-accent); color: var(--color-on-accent); }
.ax-btn.primary:hover { background: color-mix(in srgb, var(--color-accent) 88%, var(--color-background-surface)); }
.ax-btn.ghost { background: transparent; } .ax-btn.ghost:hover { background: var(--color-overlay-hover); }
.ax-btn.destructive { background: var(--color-error); color: #fff; }
.ax-btn.sm { height: var(--h-sm); padding: 0 var(--spacing-3); }
.ax-btn.lg { height: var(--h-lg); padding: 0 var(--spacing-5); }
.ax-btn.icon { width: var(--h-md); padding: 0; }

/* forms */
.ax-field { display: flex; flex-direction: column; gap: var(--spacing-1); }
.ax-input, .ax-select, .ax-textarea { width: 100%; height: var(--h-md); padding: 0 var(--spacing-3);
  background: var(--color-background-surface); color: var(--color-text-primary);
  border: 1px solid var(--color-border-control); border-radius: var(--radius-element);
  font: 400 .875rem/1 var(--font-family-body);
  transition: box-shadow var(--duration-fast) var(--ease), border-color var(--duration-fast) var(--ease); }
.ax-textarea { height: auto; min-height: 88px; padding: var(--spacing-2) var(--spacing-3); line-height: 1.4286; }
.ax-input::placeholder { color: var(--color-text-secondary); }
.ax-input:hover { border-color: var(--color-text-secondary); }
.ax-input:focus-visible, .ax-select:focus-visible, .ax-textarea:focus-visible
  { outline: none; border-color: var(--color-accent); box-shadow: var(--ring-selected); }
.ax-input[aria-invalid="true"] { border-color: var(--color-error); box-shadow: inset 0 0 0 1px var(--color-error); }
.ax-error { color: var(--color-text-error); font-size: .75rem; line-height: 1.6667; }

/* rows */
.ax-table { width: 100%; border-collapse: collapse; }
.ax-table th { text-align: left; font-weight: 500; color: var(--color-text-secondary);
  padding: var(--spacing-2) var(--spacing-3); border-bottom: 1px solid var(--color-border); }
.ax-table td { padding: var(--spacing-2) var(--spacing-3); height: 40px; border-bottom: 1px solid var(--color-border); }
.ax-table tbody tr:hover { background: var(--color-overlay-hover); }   /* instant, no transition */
.ax-table.compact td { height: 32px; } .ax-table.spacious td { height: 48px; }
.ax-list { margin: 0; padding: 0; }
.ax-list > li { list-style: none; display: flex; align-items: center; gap: var(--spacing-3);
  min-height: 40px; padding: 0 var(--spacing-3); border-bottom: 1px solid var(--color-border); }

/* status */
.ax-dot { width: 8px; height: 8px; border-radius: var(--radius-full); background: var(--color-text-secondary); flex: none; }
.ax-dot.success { background: var(--color-success); } .ax-dot.error { background: var(--color-error); }
.ax-dot.warning { background: var(--color-warning); } .ax-dot.info { background: var(--color-info); }
.ax-token { display: inline-flex; align-items: center; height: 20px; padding: 0 var(--spacing-2);
  border-radius: var(--radius-full); background: var(--color-overlay-hover);
  font-size: .75rem; font-weight: 500; color: var(--color-text-secondary); }
.ax-banner { display: flex; gap: var(--spacing-3); padding: var(--spacing-3) var(--spacing-4); border-radius: var(--radius-container); }
.ax-banner.info { background: var(--color-info-muted); color: var(--color-on-info-muted); }
.ax-banner.success { background: var(--color-success-muted); color: var(--color-on-success-muted); }
.ax-banner.warning { background: var(--color-warning-muted); color: var(--color-on-warning-muted); }
.ax-banner.error { background: var(--color-error-muted); color: var(--color-on-error-muted); }

/* overlays: the only things that float */
.ax-popover { background: var(--color-background-popover); border: 1px solid var(--color-border);
  border-radius: var(--radius-container); box-shadow: var(--shadow-med); padding: var(--spacing-2); }
.ax-scrim { position: fixed; inset: 0; background: var(--color-overlay); }
.ax-dialog { position: fixed; inset: 50% auto auto 50%; transform: translate(-50%, -50%);
  width: min(480px, calc(100vw - 32px)); background: var(--color-background-popover);
  border-radius: var(--radius-container); box-shadow: var(--shadow-high); padding: var(--spacing-5); }
.ax-menuitem { display: flex; align-items: center; gap: var(--spacing-2); height: var(--h-md);
  padding: 0 var(--spacing-3); border-radius: var(--radius-inner); cursor: pointer; }
.ax-menuitem:hover { background: var(--color-overlay-hover); }

/* loading + empty */
.ax-skeleton { background: var(--color-skeleton); border-radius: var(--radius-inner); animation: ax-pulse 1.4s ease-in-out infinite; }
@keyframes ax-pulse { 50% { opacity: .5; } }
.ax-empty { display: flex; flex-direction: column; align-items: center; gap: var(--spacing-2);
  padding: var(--spacing-10) var(--spacing-4); text-align: center; color: var(--color-text-secondary); }

@media (prefers-reduced-motion: reduce) { *, *::before, *::after { transition: none !important; animation: none !important; } }
```

Tailwind v4 projects: keep these tokens, map them in `@theme` (for example `--color-surface: var(--color-background-surface)`), and use v4 syntax with dynamic utilities (`max-w-160`, not `max-w-[640px]`).

## 11. Final checklist (verify by looking at the render, not by assuming)

1. Squint test passes; one lead and one primary action per region.
2. All labels in a region align on one left edge.
3. Zero gradients, emoji icons, glass effects, nested cards, per-record cards, fake content.
4. Only tokens used: no raw hex, no hand-written shadows, no off-scale spacing, no numeric font weights.
5. Every interactive element has hover, pressed, focus-visible, disabled.
6. Empty, loading, error, long-content states exist.
7. Looks correct in light and dark; layout holds at 1280, 1024, 768 and 390 wide.
8. Text contrast is readable; secondary text is still comfortably legible.
9. Takes screenshots or renders the page and fixes what looks off before reporting done.

Report what you built in two sentences, list any assumptions you made, and say which checks you did not run.

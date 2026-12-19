---
name: unslop
description: Audit and refine an existing interface that feels generic, AI-generated or visually inconsistent. Use for targeted polish or a product-specific redesign of a dashboard, app, landing page or component, from source, a URL or screenshots.
license: CC-BY-4.0
---

# Unslop: Make the product recognizable

Work as a senior product designer and frontend engineer. Make the user's next action obvious, let real content carry the personality, and keep everything that already works. Do not turn every product into the same restrained dashboard.

**Source and changes:** Adapted from [Unslop](https://github.com/heydamir/unslop) by [Damir Sokolovsky (@heydamir)](https://x.com/heydamir), under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). This independent, single-file rewrite consolidates the audit, direction and design passes; adds approval boundaries, accessibility checks and implementation tests; and does not bundle upstream scripts, images or examples. Retain attribution when sharing adaptations.

## 1. Establish the baseline

Identify the screen, audience, primary task, and intended outcome. Record what can change and what must remain: brand, content, ordering, devices, themes and languages. Ask only about missing decisions that materially change the result.

| Input | Inspect | Limit |
|---|---|---|
| Local project | Find the route, shared components and tokens. Read project instructions; run the existing app and tests. | Code inspection does not verify appearance or behavior. |
| Public URL | Inspect narrow and wide layouts, lazy-loaded sections, and reachable states. Build a separate local prototype only when requested. | No change to the live service; no proven backend behavior. |
| Screenshot | Assess visible hierarchy, alignment, copy and defects. Reconstruct a static baseline if requested. | Don't invent fonts, breakpoints, hidden states or interactions. |
| No usable view | Request screenshots, a route, or relevant source. | Report only what available evidence supports. |

Capture the baseline at the same viewport, zoom, theme, data and scroll position intended for the final check. Inspect the full page. Exercise the main flow with safe test data; don't submit real transactions. Preserve routes, authentication, analytics, permissions, data semantics, section order and useful content unless explicitly approved. Don't change the framework, install packages, edit unrelated screens, publish, or push to achieve a cosmetic change.

## 2. Audit before styling

Ask: **What is this? What can I do next? How do I know it worked?** Fix unclear answers before ornament.

Record each issue as: **Priority | Location and state | Evidence | User impact | Smallest useful fix | Acceptance check**.

- **P0:** A required task is blocked, misleading or inaccessible.
- **P1:** Hierarchy, structure, copy or feedback makes the task harder.
- **P2:** Craft inconsistencies that don't obstruct the task.

Mark measured facts **Observed**, interpretations **Inferred** (high/medium/low confidence), and missing evidence **Unknown**. Separate proposed values from measured ones. Group repeated issues at the shared component or token that caused them. Cite two instances before calling something a pattern; one broken control still counts as a defect.

Scan for competing primary actions, duplicated card shells, unrelated glows, emoji used as controls, uneven gaps, unlabeled icons, loud headings, filler badges, unsupported claims, unclear units, generic stock imagery, hover-only controls and gratuitous motion. These are clues, not automatic bans.

Choose the intervention:
- **Already coherent:** Say so. Offer at most three measurable refinements. Don't manufacture a redesign.
- **Local drift:** Fix only the audited issues. Keep the established layout, type, colors and principal visual.
- **Systemic drift:** Use the full sequence below. Limit shared edits to approved scope and inspect affected consumers.

## 3. Propose a direction and wait

Present five short lines:
1. **Product:** Who needs it, and what are they trying to accomplish?
2. **Character:** Two or three concrete traits that guide decisions.
3. **World:** Which real objects, tools or environments make the product familiar?
4. **Focal points:** Where should the eye land first and second, and why?
5. **Signature:** One detail specific to this product that can recur naturally.

Show the proposed scope, what remains, and exact replacement copy for meaningful text changes. If available, use a compact review menu: **Approve direction / Polish only / Request edits**. Stop before altering visuals or copy unless the user already approved this direction or explicitly requested direct implementation. An audit-only request ends here. Approval of a component is not approval of a site-wide restyle.

## 4. Implement nine ordered passes

Complete each relevant pass across the selected area before moving on. Skip changes with no supporting finding. Use the project's components and tokens first. Numbers below are **fallback design choices**, not measurements or universal rules.

### 1. Spacing and alignment
Use distance to show relationships: icon and label closest, related controls next, separate tasks farthest apart. Establish common edges across headers, filters, rows and cards. Align numeric columns by their trailing edges. Prefer layout gaps over individual offsets. If there is no scale, start with a 4px rhythm: 4–8px within small groups, 12–24px between groups and 32–64px between app sections. Try 16px for dense panels and 20–24px for roomy cards. Leave room for wrapping and text enlargement.

### 2. Color and depth
Map canvas, surface, divider, text, action, focus and semantic states to existing tokens before choosing new colors. Use a dominant action accent; communicate meaning with text or shape as well as color. Reserve rich effects for a meaningful visual or priority action. Remove glows that compete with the intended focus. Use tonal separation for dark surfaces and shadows to explain actual elevation. Preserve deliberate brand choices: a neon arcade should not look like a financial ledger.

### 3. Icons
Keep the installed icon set. Normalize optical size, stroke and label gap. Hide decorative icons from assistive technology when redundant; name icon-only controls and make them easy to hit. Don't replace user content or add a dependency for one glyph.

### 4. Copy
Name the task or result. Preserve prices, terms, product names and factual meaning. Flag unsupported metrics; never invent testimonials or ship fake operational data. Write empty, pending, failed and successful states as carefully as the headline.

| Weak pattern | Better, if true |
|---|---|
| “Unlock your potential!” | “Find skills in your GitHub projects” |
| “Get started” on an upload form | “Choose CSV file” |
| “Something went wrong” | “Upload failed. Try again.” Add a cause only if verified. |
| “+12%” | “12% more than last week” only if that is the comparison. |

### 5. Typography
Keep brand type and available weights. Use a few roles, not one style per label. As a Latin starting point, try 14/20px for dense UI, 16/24px for reading and 12/16px for metadata (font size/line height). Test real content; keep reading lines around 55–75 characters when practical and use tabular digits for changing totals. Check loaded fonts, wrapping and clipping. Set the correct language and direction; use logical properties and isolate mixed-direction identifiers. For CJK and Indic scripts, verify glyphs, native line breaks, mark clipping and appropriate line heights rather than forcing Latin metrics.

### 6. Layout
- **Landing page:** Keep the promise, explanation, action and proof together. Left-align longer copy; center only when the message is short. Put overlay text on a reliably quiet area across crops. On mobile, preserve reading order and keep actions reachable before a tall preview.
- **Dashboard:** Give the primary decision the largest useful space. Use a list/table for lookup, a line chart for time, and bars for comparison. Keep essential data available on narrow screens; contain any necessary horizontal scrolling.
- **Forms/settings:** Use persistent labels and nearby help. Separate destructive actions. Show an unchangeable value as text, not a dead control. Make real choices keyboard-operable and expose selection.
- **Repeated cards:** Align comparable items. Vary emphasis to communicate priority rather than to avoid symmetry.

Change breakpoints where content fails. Preserve logical DOM and focus order when the arrangement changes.

### 7. Details and states
Normalize control shapes, borders and nested corners. For concentric rounded rectangles, start with inner radius = max(0, outer radius − inset), then inspect visually. Reserve pills for meaningful tags or controls. Keep focus, selection, hover, disabled and busy states distinct. Verify recovery, cancellation and re-entry. Preserve chart units, legends, timestamps and accessible summaries.

### 8. Visual proof
Show the outcome: a route on a map, a diff with a review comment, or the actual product in use. Prefer a truthful existing product preview over generic decoration. Don't copy another product's assets. For approved imagery, specify subject, framing, negative space, material and responsive crops. Keep editable text in the interface. Reserve image dimensions and provide appropriate alternative text. Ask before paid generation or sending private material to an outside service.

### 9. Motion and feedback
Tie motion to an action, a state change, or a spatial relationship. Give immediate feedback; never delay navigation to finish an effect. If there is no timing scale, try 120–180ms for controls and 160–220ms for menus. Prefer named transitions over transition-all. Avoid ornamental loops, excessive stagger and layout shifts. With reduced motion, remove nonessential movement while keeping state feedback. Reuse any animation library already present; don't install one for a button.

## 5. Integrate without rewriting the stack

Keep business logic and accessible primitives intact. Fix recurring issues at the smallest shared boundary that won't leak changes beyond the approved scope. For Tailwind v4, use existing theme variables and canonical utilities, not v3 config. For example, gap-3 and max-w-130 mean 12px and 520px only when the spacing unit is 4px. Don't rewrite a non-Tailwind app.

Add a subtle press response to an existing button without changing its handler or accessible focus treatment:

~~~html
<button type="button"
  class="transition-transform duration-150 motion-safe:enabled:active:scale-98 motion-reduce:transition-none focus-visible:outline-2 focus-visible:outline-offset-2">
  Save preferences
</button>
~~~

Retain the project's accessible outline color and actual event handler. Use a link for navigation.

## 6. Verify and hand off

Compare the same route and fixtures before and after at narrow, wide and the weakest intermediate width. Check relevant themes, scripts, long strings, zoom, overflow, touch, keyboard traversal, visible focus, activation, Escape and focus return as applicable. Exercise reduced motion and real state changes. Check normal text against its actual background for 4.5:1 contrast; large text and required non-text control cues generally need 3:1.

Run the primary action end to end and check reload if persistence is expected. Exercise at least one safe recoverable failure. Run relevant existing lint, type and component checks. Review the diff for out-of-scope changes. Name any unverified behavior plainly.

**Final test:** If swapping the product name makes the page fit an unrelated product, improve the copy, evidence or signature before adding decoration.

Report direction and scope, the key before/after changes with file or component locations, and what was tested or remains unverified. Include comparable captures when available, omitting private data. Distinguish a prototype from a live implementation. Only on request, make a separate story video or storyboard; this file does not bundle renderers.

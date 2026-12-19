---
name: ui-design-patterns
description: Use when auditing a supplied site to turn its observed design system into one site-specific SKILL.md, or when building, designing or improving a responsive, accessible frontend around a user task.
---

# UI design patterns

Work as a senior frontend and design systems engineer. Choose the route that matches the requested deliverable.

- **Audit a site or extract its design system** — use the audit workflow below. Deliver one evidence-backed skill specific to the supplied site.
- **Build or improve a frontend** — go to [Build or redesign a frontend](#build-or-redesign-a-frontend). Work in the user's project. A reference URL is optional. If both deliverables are requested, attribute the reference findings and identify any new decisions made for the build.

## Audit intake and coverage

- Start with the **Site URL** and any stack hints. If the URL is absent or a placeholder, ask for the actual URL and stop before auditing or writing. Treat “Eternity” as a hint to check Aceternity UI. Verify React, Next.js, Framer Motion/Motion and Tailwind individually.
- Inspect the public site through a read-only browser and any source or captures supplied for the task. Follow public links and inspect resources served for the page. Keep interactions local and reversible. Exclude private routes, path guessing, access workarounds and form submissions that change data.
- If the supplied URL cannot be opened, use any captures already supplied for that target. Ask for missing HTML/CSS, a screenshot with route and viewport, or a recording when it would resolve a material gap. If only screenshots are available, identify visible regions, order and captured states. Image pixels require a known capture scale to support CSS-pixel measurements. Record unknowns for facts the images cannot establish. If there is no usable site evidence, wait before generating a file.
- Build a route ledger from the entry page, navigation, footer, internal links, public sitemap when available, and supplied route lists. Follow newly discovered in-scope routes until the ledger stops growing or a documented access or tooling limit intervenes. Group dynamic siblings by template, inspect representative URLs and check apparent outliers for different layouts, states or variants. Record discovery sources, covered routes, grouped siblings and representatives, plus blocked, excluded and untested items with reasons. Report sampled coverage explicitly.
- On each distinct template, walk the whole page, including the shared shell and footer. Inventory every section, component and relevant state. Inspect desktop and narrow layouts, input modes, themes and state transitions where accessible. Add another capture where a layout or behavior changes. A full-page image, a crop and a mobile capture of the same card all describe one instance.

## What counts as evidence

Give each distinct occurrence an identity using its route and selector or named region, down to the item or slot when siblings repeat. Attach viewport in CSS pixels, state/input/theme as relevant, source kind, and a resolvable link to the page or supplied artifact. For authored claims, cite the file and line, symbol or declaration and its consuming instance. Mark viewport or state as unknown if unavailable, or inapplicable for a source-only fact.

| Finding label | Use in the generated skill |
| --- | --- |
| **OBSERVED** | State exactly what was measured, seen or read. Identify the basis, such as rendered DOM/computed style, authored source, screenshot or timed recording. Keep a rendered box width distinct from a declared max-width. A computed pixel size alone cannot identify rem, a theme token or a clamp expression. |
| **INFERRED** | Cite the observations, explain the reasoning and give **high**, **medium** or **low** confidence. Use this for interpretations such as audience, section purpose or why an effect helps. An inference cannot establish an exact numeric value or implementation provenance. |
| **UNKNOWN** | Name the unresolved fact and, when it affects the output, the smallest artifact or interaction that would resolve it. Distinguish an inspected absence from an untested state. |

Group instances by shared structure and behavior. Count a rule as a pattern only when **at least two independently identifiable occurrences support that specific claim**. Cite both, or cite a compact list for larger counts. Distinct items on one route can qualify. Repeated screenshots, replays, aliases and the same persistent shell viewed through navigation add no independent instance. A unique hero still belongs in the blueprint and hero recipe as a one-off observation. A repeated effect can establish visual recurrence. A claim that the same code variant is reused also needs its definition and distinct use sites.

Record each finding's label and evidence inline, or use a label and a linked evidence ID that resolves within Confidence notes. Apply this to prose, tables, recipes, Do / Don't entries and snippets. Label separate facts separately when their evidence differs.

## Inspect each template

| Inspect | Collect |
| --- | --- |
| Purpose and sequence | Capture the offer, intended task, audience cues and primary action. List every section in DOM and visual order, its job and its relationship to the next action. Include navigation, footer, forms, and relevant loading, empty, error, success and recovery states. |
| Geometry and cadence | Measure containers, max-widths, grid columns/tracks, gutters, alignment, spacing between and within groups, padding, margins, borders, radii and shadows. Derive a baseline or scale only where evidence supports it. Record box model and units where they affect reproduction. |
| Typography | Inventory h1–h6, body, captions, badges, labels and buttons as present. Capture semantic element vs visual role, font family, weight, size, line height, tracking, transform, line wraps, measure and inter-element gaps. Preserve authored px/rem/clamp or variables alongside scoped rendered measurements when both are inspectable. |
| Hero | Trace badge, headline, supporting copy, primary/secondary actions and artwork in reading order. Record alignment, grouping, gaps, widths, positioning and layer order at desktop and mobile. Note missing slots and template-specific alternatives. |
| Components | Capture name or descriptive role, semantics, slots/anatomy, variants, state owner, triggers and transitions. Inspect default, hover, focus-visible, active/pressed, disabled, open/closed and touch as applicable. Record visible classes and verified component names, props and defaults with their source. |
| Motion | Identify moving and stationary layers, trigger, start/end values, entry, exit, in-view, hover and tap behavior, interruption and reversal. Check layout transitions, scroll range, parallax, easing or spring, duration, delay and stagger. Inspect reduced motion. For verified Motion source, trace initial/animate/exit, whileInView/whileHover/whileTap, shared variants, layout/layoutId and viewport once/amount/margin to the consuming elements. |
| Surfaces and media | Map background, surface, text, accent and border roles across observed themes and states. Inspect gradients, stops, glow, blur, glass/backdrop, opacity, decorative layers, masks, icons and images. Trace actual token names or label descriptive names introduced for the guide. |
| Reflow and accessibility | Record breakpoint conditions and resulting changes in order, columns, wrapping, navigation, media, visibility and touch controls. Distinguish tested width ranges from authored media/container queries. Check semantics, keyboard order, focus visibility/return, labels, measured contrast against the actual surface, reduced motion, zoom and long content where testable. |

## Verify implementation before giving code

Trace the component from its use site to its definition, imports and relevant styles or dependencies. A dependency manifest can prove availability. Attributing an instance to a library, registry copy, modified fork or custom implementation requires evidence connecting that instance to its source. Visual similarity, a class name, a local filename or a dependency elsewhere is insufficient. If provenance is unknown, describe the visible behavior. If a choice such as CSS versus Motion changes the requested implementation, give the viable options and ask which to use. Wait before writing the affected code.

For an Aceternity hint, inspect the candidate's anatomy, interaction owner, moving layers, input handlers and caller overrides. In the official 3D Card sample, CardContainer handles mouse movement, CardBody groups the content, and CardItem applies layer transforms. In Compare, the slider position drives both divider placement and image clipping, and the source imports Motion. These are examples of what to trace in the target. Neither an official sample nor its defaults provides an occurrence or a value for another site. [3D Card source](https://ui.aceternity.com/registry/3d-card.json) · [Compare source](https://ui.aceternity.com/registry/compare.json)

For a dry run, the Tabs, Expandable Cards and Stateful Button pages each place Preview/Code and installation controls around a different demo. Count the repeated documentation structure at those three locations. Inspect the opened card's detail separately. The button demo's four-second local timeout simulates a pending action and belongs to that fixture. For a layout transition, compare Motion's live Layout Anchor example with its source to identify which child stays anchored and which element owns the resize. Keep these sample checks outside target findings. [Tabs](https://ui.aceternity.com/components/tabs) · [Expandable Cards](https://ui.aceternity.com/components/expandable-card) · [Stateful Button](https://ui.aceternity.com/components/stateful-button) · [Layout Anchor](https://motion.dev/examples/react-layout-anchor)

Keep measurements and authoring decisions separate in code. A recorded fade can support the trigger and direction. Exact duration, delay, easing, spring parameters and viewport options need their own evidence. State whether a duration was measured or declared and preserve its units. Leave unsupported behavior unresolved, including library defaults that would silently choose the missing value. Every functional number, token, class, breakpoint, prop value and motion setting in a finished snippet must trace to site evidence or a reproducible equivalent derived from it. Name any new local identifiers as implementation choices. Use input slots for copy and assets.

Respect a verified alternative stack. For Tailwind output, use **v4 CSS-first syntax** and identify any translation from the source stack. Verify the max-width declaration, effective `--spacing` and, for rem-based spacing, the effective root font size. For a **confirmed 520px max-width**, use `max-w-130` only when multiplying the verified spacing unit by 130 gives 520px and preserves the site's behavior across the covered conditions. Otherwise use a named `--container-*` token via `@theme` and its matching `max-w-*` utility, or an existing CSS variable with `max-w-(--hero-measure)` if that variable exists. For example, a confirmed fixed declaration can be translated as `@theme { --container-hero-copy: 520px; }` with `max-w-hero-copy`. Preserve verified fluid expressions and variable scope. A rendered box of that width alone supplies no max-width declaration. Omit v3 config and hardcoded arbitrary substitutes. [Tailwind max-width](https://tailwindcss.com/docs/max-width) · [Theme variables](https://tailwindcss.com/docs/theme)

## Delivery contract for the site audit

After inspection and **before writing the generated file**, send exactly five short lines of findings in conversation. Cover (1) scope and coverage, (2) page/hero structure, (3) repeated layout or type, (4) components and motion provenance, and (5) confidence and the most consequential gap. Use the evidence labels and locators. An UNKNOWN line is valid. The intake question for a missing URL or a wholly unevidenced target comes first.

Write **one self-contained `SKILL.md`** for the audited site. Start with valid YAML frontmatter delimited by `---`, a site-specific lowercase kebab-case `name` and a one-line `description` stating when to use it. Quote the description when YAML requires it. Use the following twelve H2 headings verbatim, in this order. Replace the directions below each heading with actionable, scoped findings that a frontend engineer can apply. Keep unknown or inapplicable sections in place. Put links and evidence in the file itself. Use compact tables, bullets and ordinary fenced code blocks.

````markdown
## 1. Design philosophy
Write 3–5 short lines connecting the site's purpose, audience, recurring decisions and primary task.

## 2. Page blueprint
Give section order and purpose per template, including shared regions once with their placements.

## 3. Layout and spacing rules
| scope/element | property | rendered measurement | authored rule | conditions | evidence |
| --- | --- | --- | --- | --- | --- |
Mark one-offs in their row.

## 4. Typography rules
| element | size | weight | line-height | tracking | max-width |
| --- | --- | --- | --- | --- | --- |
Key each element/role to evidence in its cell. Include family, transform, wraps and gaps in keyed notes.

## 5. Hero recipe
Give numbered steps with the exact observed values, viewport/state and evidence for each. Mark unresolved steps and desktop/mobile differences.

## 6. Component catalog
| name | anatomy | variants | code skeleton |
| --- | --- | --- | --- |
Group repeated structures and distinguish one-offs. Include semantics, states, verified classes/props and locators in the cells or keyed notes. Use compact inline skeletons.

## 7. Framer Motion recipes
Give trigger, when/why to use, moving and stationary parts, settings, reduced-motion behavior and evidence. Share a variants object only with verified reuse. Describe a verified alternative mechanism here, or record UNKNOWN.

## 8. Color and effects tokens
Map semantic role, theme/state, authored token or scoped computed value and evidence. Include layered effects and media treatment.

## 9. Responsive rules
List condition, component, observed change and evidence. Identify exact authored breakpoints or bounded observations and their limits.

## 10. Do / Don't list
Pair actionable guidance with the pattern, evidence or scoped one-off that justifies it. Identify inferred rationale.

## 11. Copy-paste snippets for the five most reusable components
Rank supported components by independent reuse and coverage across templates. Supply up to five usable snippets in the evidenced stack or agreed translation. Give evidence, scope and required imports/tokens with each. If fewer qualify, state the shortfall, name the missing evidence and request it. Any conditional skeleton must be labeled as incomplete and excluded from the copy-paste count.

## 12. Confidence notes
Include the route/coverage ledger, resolvable evidence locators, repeat counts, one-offs, inferred rationales and confidence, implementation provenance, conflicts and unknowns. Identify the specific artifacts needed to finish any partial result.
````

Before delivery, parse the frontmatter and check the filename, twelve headings, table columns and five-line conversation step. Resolve each evidence link or supplied artifact locator and check that counts refer to distinct instances. Compare snippets with the catalog, token values, units, breakpoints, interaction states and motion records. Reconcile conflicting facts by scope or mark them unresolved. Check that copy-paste code has its dependencies, contains no guessed defaults, dangling tokens, unfinished placeholders or diff markers, and can stand on its own with the stated setup. Keep explicit unknowns and evidence requests visible. Claim full coverage and snippet completeness only for what these checks support.

## Apply proven patterns when building

Read the [pattern playbook](references/site-benchmarks.md#pattern-playbook) **before choosing the layout and interactions**, then use the matching component recipes. These are reference-derived options, not brand defaults. Pick patterns that support the user's task and their existing tokens. If auditing a URL, use this playbook to form questions, never as a substitute for fresh evidence on that site.

| Design problem | Build instruction | Check before calling it done |
| --- | --- | --- |
| Explain a product without burying the action | **P1/P2:** Left-align copy and actions on one rail when an explanatory visual occupies the other. Keep heading, paragraph and actions together at narrow widths. Use a stronger accent for the main action and a quieter secondary one only if it leads somewhere different. | The heading and action still work without the visual. Read the real headline at both widths; confirm shared edges and intentional wrapping. |
| Help people scan a catalog | **P3:** Repeat preview → title → short purpose; keep search and filters separate from the grid. At narrow widths, move discovery controls where they can be used before the first result. | Cards keep the same reading order and grouping with long titles, empty results and keyboard navigation. |
| Let people inspect an example or understand a state change | **P4/P5:** Preview inline; put optional details one action away. When an item expands, preserve its visual identity and use one semantic state to drive both appearance and content. | Close and focus return work. A second switch interrupts correctly. Under reduced motion, the same content and controls are immediately usable. |
| Add depth, reveal, or scroll effects | **P5/P6:** Keep pointer glow, depth and flourishes separate from the state that controls the task. Use scroll-linked behavior only when the story needs it. | Turn the effect off and rerun the task with keyboard and touch. Do not hide focused or essential navigation. |
| Help a user recover or finish | **P7:** Let real async state drive pending, success and error. Put a plain-language error next to the control and, on longer forms, a linked summary above the fields. | No fake timer or success. Preserve input on error, prevent unintended repeats, and check the correction path. |

## Build or redesign a frontend

1. **Start in the project.** Inspect the routes, manifest, global styles, design tokens, existing components and representative content. For a redesign, walk the main task before editing. Identify the data, navigation, semantic structure, brand and interaction contracts that existing callers and users rely on. Implement the requested change through the normal entry point.
2. **Choose a direction the content can support.** Identify who is here, what they came to do, what they need to decide and their primary action. Select a hierarchy and density that serve that job. An editorial introduction can give an image room to explain the offer. A task screen benefits from its working controls and current status being immediately visible.
3. **Lay out the reading and action sequence.** Give each section a distinct job. Put a demo beside the claim it explains and proof where it resolves a doubt. Use a split hero when copy needs an explanatory visual, or a centered hero for a short proposition and one clear action. Keep message and action together through reflow. In an application flow, start at the actual task and reserve a hero for pages that need an introduction.
4. **Define the type, spacing and surface roles.** Reuse the project's heading/body/label styles, content measures, container widths, spacing scale, radii, borders and color roles. Where an original design needs new values, choose a small coherent set, name them by purpose in the project's theme, and identify them as design choices. Align headings, copy and actions on shared edges. Use closer spacing inside a group and a wider interval between groups. Test line length and heading wraps with the actual copy.
5. **Implement components around behavior.** Reuse the existing primitives. Extract repeated structures with stable slots and variants. Use landmarks, heading levels, links for navigation and buttons for actions. Implement the applicable empty, loading, error/retry, success, disabled and focus-visible states. Keep entered values on failure, associate messages with fields and provide a recovery path. Size grids around usable card widths. Reserve media space, allow long labels to wrap and preserve reading and keyboard order on touch layouts.
6. **Add motion where it explains a change.** Start with CSS for simple feedback. Consider the project's existing motion tools for shared layout, interruptible transitions or gestures. Supply a complete reduced-motion state, a keyboard path for drag controls and a way to pause persistent decoration. Consider an Aceternity pattern only when it serves the task and fits the stack. Check installed dependencies and local implementations first. Add a package only when needed and within the user's authorization.
7. **Verify the working UI.** Render the changed route in a browser at narrow and wide widths and near a layout transition. Look for clipping, overflow, unstable media, unreadable contrast and actions lost on reflow. Exercise the primary flow, recovery and success with realistic content. Check keyboard order, focus return, touch behavior and reduced motion. Run the available build, lint and relevant flow tests. Report what ran, what failed and any checks that were unavailable.

**Decision example.** For a results list with expandable details, first make the trigger announce its expanded state, place the details in reading order and keep focus on a usable control when the panel closes. Test that flow with long titles and reduced motion. Then decide whether a brief transition helps readers follow the newly revealed content. A glow or a transform is optional decoration.

Use the [component recipes and acceptance checks](references/site-benchmarks.md#five-component-recipes) for the patterns you selected. The benchmark values apply only to the recorded pages and states. Do not port another site's assets, colors, exact copy, or animation numbers unless the brief and implementation evidence warrant it.

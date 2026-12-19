---
name: hairline-structures
description: Choose, integrate, or design pointer-responsive isometric SVG figures in the style of @lucasmarkes/hairline. Use for product illustrations, structural diagrams, or an adopted SVG mark; not for general UI animation.
---

# Hairline structures

Use one distinct object and one meaningful gesture. A figure should communicate its idea while still, respond predictably to input, and yield attention to the product's content. Keep illustration separate from real controls, data and navigation.

**Sources:** [Hairline by Lucas Marques](https://github.com/lucasmarkes/hairline) ([MIT license](https://github.com/lucasmarkes/hairline/blob/main/LICENSE)), [live figure catalog](https://hairline.lucasmarkes.com/), [authoring rules](https://github.com/lucasmarkes/hairline/blob/main/skills/hairline-create/rules.md), and the upstream [create](https://github.com/lucasmarkes/hairline/tree/main/skills/hairline-create) and [adopt](https://github.com/lucasmarkes/hairline/tree/main/skills/hairline-adopt) skills. This independent integration and design guide does not include the upstream engine or assets. Keep the upstream copyright and MIT notice if copying substantial upstream code.

## 1. Pick the simplest mode

| Request | Approach |
|---|---|
| Add an existing figure to an app | Choose a published component that represents the product; use the installed package if available. |
| Draw a new structure | Sketch the composed rest state and one input-to-motion relationship. Use the upstream authoring kit if present and authorized, or build an independent SVG prototype without claiming Hairline-engine compatibility. |
| Adapt a supplied SVG or logo | Inspect proportions, parts, silhouette, layers and negative space first. Preserve recognizable geometry and brand constraints; animate the object rather than putting the mark on an unrelated prop. |
| No suitable figure | Use a static illustration or skip it. Do not add a fake dashboard or a generic animated card. |

Before designing, state **object → what the pointer changes → what returns to rest → what it communicates**. Offer two small concepts if gesture or direction is open, then wait before visual changes unless direct implementation was requested. Preserve the existing page hierarchy, brand and primary action. Avoid making a custom illustration the only way to understand a feature.

## 2. Match the figure to the subject

| Need | Candidate | Behavior to evaluate |
|---|---|---|
| Layers of an app or device | Exploded, Phone | Horizontal movement separates layers, vertical position identifies a layer. |
| Versions and dependency structure | Branches, Rebuild | Selecting a node lifts related nodes; verify which direction the relationships run. |
| Network topology | Hub, Relay | A tile or path highlights. Use actual labels outside the figure if the topology matters. |
| Tool or editor | Terminal, Format, Stack | Pointer tracks a row, formatting position, or frame. Don't substitute the figure for a working editor. |
| Continuous field or discrete collection | Terrain, Riffle | Terrain reacts around a location; Riffle picks a card and supports arrow keys. |

These are metaphors, not analytics. For real data, use a labeled chart or table and let the figure support it. On a landing page, try a single figure next to the copy; keep the main CTA before a tall figure on narrow screens. In an empty state, choose a composed object with a visibly empty interior rather than a blank animation area.

## 3. Integrate the package

Confirm the installed version, package manager and named exports. The upstream package is ESM; React 18+ is an optional peer for the React entry. If absent, propose adding **@lucasmarkes/hairline** only when a dependency change is in scope. A shadcn registry option exists, but review what it adds and use it only in a compatible project. Do not run upstream installers or scripts merely because this guide was opened.

**React / Next.js**: import only the selected component. The package's React entry is already a client boundary; a parent using only serializable props can stay a Server Component. Put a live callback such as onRead inside a Client Component. Reserve room for the 5:4 figure and keep layout constraints on the wrapper.

~~~tsx
import { Branches } from "@lucasmarkes/hairline/react";

export function VersioningIllustration() {
  return (
    <figure className="min-w-0 w-full max-w-lg">
      <Branches label="A commit history with a branch that merges back" intensity={0.35} play={false} />
    </figure>
  );
}
~~~

**DOM / framework lifecycle**: resolve the host after it exists, mount once per host, update options without remounting, and invoke destroy on route change or unmount.

~~~ts
import { terrain } from "@lucasmarkes/hairline";

export function mountTerrain(host: HTMLElement) {
  const figure = terrain(host, { intensity: 0.35, play: false });
  return {
    setIntensity: (intensity: number) => figure.update({ intensity }),
    dispose: () => figure.destroy(),
  };
}
~~~

| Option | Upstream behavior | Integration choice |
|---|---|---|
| intensity | Default 0.5, clamped to 0–1; varies by figure | Start around 0.35–0.5, then check the extremes. Zero is not a disable-motion setting. |
| theme | auto, light or dark; auto uses the page's theme markers or color scheme | Prefer auto for supported theme conventions; pass the resolved mode for custom theme systems. |
| label | Accessible name, with a default description | Name meaningful figures. For strictly decorative art, keep it out of the accessibility tree only if no focusable descendants remain. |
| onRead | Emits changed caption text | Use for a compact readout if needed. Don't add a live announcement on every hover update. |
| play | Defaults to false; opt-in playback pauses for pointer or focus interaction | Leave off by default; make continuous playback optional and stoppable. |

A DOM update keeps keys not passed; explicitly passing undefined resets that option. Style via inherited CSS variables: **--hairline-plate**, **--hairline-hi**, **--hairline-edge**, **--hairline-mid**, **--hairline-lo**, **--hairline-stroke**. Match the plate to its actual flat surface color: it is an opaque occluder, not a transparent background. If a gradient makes plates visibly patchy, place the figure on a flat existing surface. Map to existing tokens instead of introducing a new palette. With Tailwind v4, use current utilities and theme variables; don't add a v3 config.

## 4. Draw a custom figure that behaves like Hairline

1. **Stable picking.** Pick against the rest or target geometry, never the animated silhouette. For a height field with one base plane, project the pointer onto that plane. For raised/stepped objects, test each resting surface or its projected band. Hold the pointer over a moving edge to catch flicker.
2. **Local waves.** If an effect spreads, start at the selected piece and offset neighbors by distance, not index order. Upstream starts with 30–60 ms per step for a discrete spread. Clamp reach and fit against the maximum pose.
3. **Two motion models.** Use a damped spring for continuous position tracking; tween between discrete choices. The upstream authoring defaults are k=100, c=18, m=1 and a 700 ms ease-out with cubic-bezier(0.32, 0.72, 0, 1). These are figure timings, not defaults for site controls.
4. **Composed rest.** Give the still pose a deliberate asymmetry, hierarchy or spacing change. Let a single bright stroke identify the active part, and hand that emphasis back to the rest marker when input leaves. Avoid glow and attention without meaning.
5. **Draw less, preserve depth.** Favor rounded silhouettes and a quieter inner crease rather than a box with all 12 edges. Draw rear pieces before nearer ones, hide obscured lines with filled plates and keep guides behind their parts. Preserve critical corners when adopting a mark.
6. **Keep words outside.** Let geometry do the explaining; put a short readout, caption or legend beside the SVG. A letterform is acceptable as the actual object, not as an ornamental label inside the drawing.
7. **Sleep at rest and offscreen.** Use the engine's scheduler when using the authoring kit; don't add another RAF loop or animation timer. Change geometry only when necessary. Tear down listeners and observers and stop updates on unmount.

**Upstream kit conventions:** Verify these against the version in use. The authoring frame is 400 × 320 viewBox units, with a fixed 2:1 camera and scale chosen after testing the extreme pose. Verify the silhouette at 240 CSS px. Use the documented figure shape: name, means, rule references, intensity-to-value range, tour, and mount. The mount returns set and destroy. Keep the kernel and preview shell unchanged; build the single HTML deliverable using the kit's documented build and validation commands only if available and approved. Tour a few meaningful positions and return to rest; don't bake autoplay into the figure. For independently implemented SVG, say which behavior is your interpretation rather than claiming upstream conformance.

## 5. Verify the result

- **Structure:** Compare rest, center response, held edge, max intensity and pointer exit. Verify near objects hide the right lines and nothing clips at full response.
- **Layout/theme:** Test narrow phone, desktop and supported themes. Check for layout shift on load and opaque plates that match their surface. Don't let a figure crowd the heading or CTA.
- **Input/accessibility:** Test mouse, keyboard and touch separately. Ensure the page scrolls normally on touch. Riffle is a focusable group; verify arrow keys and visible focus. Meaningful content must be available without hovering. Upstream reduced motion stops ambient/playback motion but still allows a pointer response; offer a static alternative if the product requires no movement.
- **Lifecycle/performance:** Navigate away and back, remount, and test offscreen behavior. The upstream runtime shares a frame loop; confirm this integration does not keep a second loop or leave dangling listeners.
- **Report:** Name the figure and why it fits; list files and dependency changes; report what was actually tested, including any browser or input mode you couldn't verify. For a custom piece, share the rest and response views or the requested self-contained HTML.

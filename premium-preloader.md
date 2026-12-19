---
name: premium-preloader
description: Build or refine a full-screen editorial page intro with staggered type, diagonal photo streams, a logo beat and a split-curtain reveal. Use for a Struxent-style preloader, logo/image sequence, or replayable brand intro.
---

# Premium Preloader

Build a brief editorial intro, not a gate that holds the page hostage. Render the real page from the start; treat the intro as a removable decorative layer. Use this for brand-led entrances when requested, not routine route changes or application loading.

## Reference notes

[Struxent’s public Framer demo](https://premiumpreloader.framer.website/), inspected at 1280×720 and 390×844 on Dec 19, 2026. Both selectors and replay were exercised.

| Evidence | What transfers |
| --- | --- |
| OBSERVED: Both modes start with centered dark text sharpening one word at a time, framed by four small square registration marks on an off-white stage. | Color stays quiet until the imagery arrives. Compose the shared opener once. |
| OBSERVED: Images → Logo: the opener gives way to two overlapping streams of rounded editorial cards. The wordmark appears over the tail of the streams, then resolves alone at center. | Let imagery hand attention to a calm logo hold; do not replace either stream with a slideshow. |
| OBSERVED: Logo → Images: the same text opener still runs first, then the wordmark appears before or overlaps the arrival of the leading cards. | Adjust the handoff order; do not reverse the entire timeline. |
| OBSERVED: The left and right images travel diagonally in opposing directions with soft edge falloff. Red, scarlet and orange imagery dominates across both streams; occasional cool-lit highlights add contrast. | Give both streams consistent crops and rhythm; leave a clear center for copy and mark. |
| OBSERVED: Left half of the curtain rises to reveal the bottom-left; right half drops to reveal the top-right. The hero shows beneath while the last cards leave. | Use two half-width masks over an already-rendered hero, not a global fade or a single panel. |
| OBSERVED: Bright portraits give way to a red, full-bleed hero with a dark left text zone, large white headline and a dark translucent replay panel. Mobile reframes the portrait, compresses card stacks against the edges and positions the controls lower. | Keep artwork vibrant, interface surfaces quiet and controls legible. Preserve the product’s own brand. |

**Measured on the reference, not mandatory tokens:** Desktop hero copy starts x=56 px. Headline Clash Grotesk 100 px / 92 px, tracking −5 px; eyebrow Inter 12 / 14.4 px with +2 px tracking; body Inter 19 / 26.6 px, measured width 470 px. At 390 px the copy starts x=24 px, heading is 65 / 61.1 px with −5 px tracking, eyebrow 10 / 12 px with +1.5 px tracking, body 16 / 22.08 px. Sequence buttons are 40 px high with an 8 px gap on both sampled widths. These are rendered measurements, not breakpoint or token declarations.

**INFERRED (high):** Repeated contrast between still center and active edges gives the cascade energy without competing with the mark. **INFERRED (medium):** Matching color grade across cards and hero makes the motion feel like the cover opening on the same story. **UNKNOWN:** Authored timings, easing, path math, exact color tokens, implementation library and breakpoints; source keyboard, physical touch and reduced-motion behavior were not verified.

## Build the sequence

1. **Inspect the host.** Reuse its palette, fonts, hero, and animation utilities. Use original or licensed artwork; do not fetch the reference assets or use its branding. Match the mood through a tightly graded set of crops, not decorative gradients everywhere. Keep important faces and text outside each other's zones at narrow and wide sizes.
2. **Assemble the stage.** Mount one fixed overlay with a neutral background, two clipping halves, two independently positioned card tracks, a centered phrase, and a wordmark. Keep the tracks anchored to the half they disappear with, and put the centered mark above both halves until its phase ends. Keep image aspect ratios and reserved sizes stable, use crop/object-position rather than stretching, and fade the track at its exiting edges if needed. Give any Skip button its own focusable layer. Use redundant/decorative content as hidden to assistive tech; do not hide functional controls.
3. **Build the card stream, not a stack of unrelated fades.** Use a list of poses per path (off-canvas, just visible, diagonally across, then off-canvas). For each card, sample the same path with a per-index start offset; use a second path trending down on the right, up on the left. Preserve one stacking order within each track. Let cards overlap, not collide as disjoint tiles. Keep the center zone clear; on narrow layouts tighten horizontal travel and card width before removing imagery. Animate transforms and opacity first; keep blur local to short text and verify masks on lower-powered devices.
4. **Sequence attention.** Both modes start with word-level opacity and local blur resolving to crisp type. Images → Logo starts the tracks, fades the words with overlap, and resolves the mark as the tracks clear. Logo → Images resolves the mark right after the opener and hands off to the starting tracks. If the user only needs one mode, do not add a demo picker. End both modes with the opposing split; use vertical transforms with full cover at start and no overlay at finish. Show hero instantly if motion is off. Don’t fake progress or add a second hero intro that duplicates the curtain.
5. **Select an engine.** Prefer the host’s existing Motion or GSAP if already used in the relevant surface; otherwise use Web Animations API or CSS keyframes with one abortable controller. Do not add a library just for this effect. In Next.js App Router, keep the hero server-renderable and put orchestration in a small client component. With Tailwind v4 use CSS-first tokens for reusable colors/geometry and dynamic utilities when possible; put timeline values in named settings, not tangled utility chains.
6. **Tune with a budget.** New implementation starting point, not measured: sequential word staggering around 100 ms, overlapping card starts around 80 ms, a brief 250–400 ms clear mark beat, and a 500–750 ms curtain. Use a total cap appropriate to the app; try around 2.5–3 seconds for autoplay, including any asset wait, and let Skip act immediately. Start the countdown independently of asset readiness, so slow devices do not get a longer delay.

## Control and failure contract

- Base state is `done` (hero visible and interactive); only mount the UI-blocking overlay after an eligible client run starts. Preserve this safe default on no JavaScript, failed hydration or reduced motion. Start the intro early or skip it; don't cover a page the user already started using. If asked for once per session, mark the session on a successful finish or intentional skip, tolerate blocked storage and never apply the flag to explicit replay.
- One controller owns `preparing → playing → exiting → done`, a run identity, scope for animations and timers, and a watchdog deadline that covers every phase. A fresh run cancels the old one, samples its mode once and restores clean initial styles; stale completion handlers must never close or mutate a newer run. Abort pending phases before removing an overlay on skip, route change, preference change or unmount. Use idempotent teardown and clean up React Strict Mode retries. Avoid waiting for a transition event alone.
- Use bounded decode for a few appropriately sized same-origin or explicitly allowed card images. If a decode fails, omit that card and preserve layout, or skip the cascade if not enough images remain. Don't gate on all images, fonts, unrelated API requests or decoration.
- If blocking underlying clicks, block underlying keyboard focus too (for example, scoped `inert`), and keep Skip reachable and visibly focused; restore focus to the replay trigger or another meaningful page target when done. Restore prior scroll/inert values and clear any listeners; do not assume you own the entire document lifecycle. Nothing invisible should intercept pointer input after teardown.
- Use a named native radio group if the modes are a mutually exclusive setting; use real buttons for Replay and Skip. Keep selection accessible and distinct without relying on color alone. Reduced motion preserves the content and controls, not just the visual endpoint of a long hidden layout animation. Do not announce staged words or simulated progress as loading updates. If the site is actually loading, expose only real status.
- Make contrast survive every hero crop. Use `object-position` tuning with a focal point, then add a localized scrim where contrast calls for it. Keep live content clear of badges, safe-area insets and the replay panel. Test actual input and typography rather than assuming the desktop layout scales linearly.

## Verify through the page

| Check | Pass condition |
| --- | --- |
| Desktop and small viewport | Card paths read as two streams, center stays clear, masks reveal opposite halves without a visible seam; hero copy fits at narrow and widened text sizes. |
| Both modes and rapid replay | Shared opener stays the same; mark/card order differs; the last action wins; no layered timelines or flash after completion. |
| Skip and interrupted runs | Immediate reveal and no residual overlay, focus trap, simultaneous animation or scroll lock after skip, route change or unmount. |
| Reduced motion and no JavaScript | Page and primary action remain accessible immediately. |
| Slow/blocked image and missing font | Deadline still resolves; no permanent white screen, layout jump, missing Skip or unusable controls. |
| Real controls | Keyboard selection, focus and Replay behave predictably; touch targets stay usable. Confirm reduced motion and mobile emulation separately from actual devices. |

When delivering, point the developer to the scene settings for card order, travel/stagger, logo hold and split exit; state precisely which checks ran. Do not claim the original Framer runtime, curves, or durations were reproduced unless measured.

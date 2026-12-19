---
name: video-editing
description: Edit live screen recordings into smooth product demos using cursor-led camera motion, privacy masks, concise captions and synchronized sound. Use for portfolio videos, software walkthroughs and reference-based demo edits.
---

# Video editing for product demos

Show what the user did, how the interface responded and why the result matters. Keep the original recording as the timeline. Let movement within the app connect the shots.

## What the reference taught us

[Meet Skydive in ChatGPT](https://www.youtube.com/watch?v=PTuBIC_1tmc) by OpenAI, reviewed 18 December 2026. The sampled sequence alternates wider computer views, angled calendar details, a live-action cutaway and a close-up of the cursor near an event. The wider framing establishes context. Moving closer makes the next action easy to follow.

For Skillora, a virtual camera reproduced the angled views and changes in distance over live recordings. We kept real typing, loading, scrolling and filter changes. We added a pointer, click rings, privacy masks, brief captions and original sound. We skipped live-action cutaways because the source only showed the screen.

## Edit the successful path

1. Check each source for duration, dimensions, frame timing, audio and pointer visibility. Watch representative sequences from any reference. Note where the camera starts, what it follows and when it settles.
2. Review the whole recording, then inspect short windows around interactions. Map source times to output times. For each beat, record the target, click time, visible response, framing and sensitive regions.
3. Open inside the product. Keep the shortest successful path from input to result. Remove retries, failures, unrelated tabs and long waits. Keep enough loading feedback to connect each click with its outcome.
4. Use explicit cuts across removed intervals. Never interpolate source time across a failed section. Match the framing or direction of movement on both sides. Avoid slide transitions, static screenshot sequences, persistent panels and decorative title cards unless requested.
5. Crop browser chrome, notifications, hover URLs and desktop controls. Mask personal details in source coordinates before camera transforms. Track them through scrolling. Cover secrets opaquely. Inspect the first and last frames of every mask.
6. Add short captions when the result needs explanation. Keep them clear of the target. Preserve useful source sound. For silent footage, consider quiet original or licensed music with subtle typing, click and result cues synchronized to the final timeline.

## Camera and movement recipe

Treat these settings as starting points from Skillora. Adapt them to the interface and delivery size.

- Establish the view at about 75% of source width. Tighten to 40–60% around a key control. Keep its label and enough surrounding UI visible.
- Animate camera center, crop width and angle separately from the cursor. Start moving as the pointer approaches, settle about 0.1 seconds before the click, then hold through the response. Pull back when the viewer needs context.
- Ease most moves over 0.5–1.2 seconds. Clamp normalized time u to [0,1] and interpolate each keyframe using u²(3−2u). Avoid zooming on every small action.
- Use subtle perspective and roughly 1–2 degrees of rotation. Check all four projected corners against the safe screen area. Reduce tilt if text distorts.
- Keep the native cursor when visible. If absent, animate one overlay through confirmed targets. Project it through the same camera transform. Add a brief press and a fading ring lasting about 0.35 seconds. Avoid double pointers.
- For uneven scrolling, align adjacent frames in the moving content column. Interpolate vertical offsets only for strong matches. Exclude sticky headers and sidebars. Check for seams and duplicated text. Fall back to source motion if alignment is uncertain.
- Sample variable-rate footage by presentation timestamp. Render camera and pointer movement at the output frame rate. A 60 fps export cannot recover missing source frames.

## Skillora example

The finished edit ran for 26.5 seconds at 1280 × 720 and 60 fps. It used Python, Pillow and GStreamer with H.264 video and AAC audio. Equivalent editing tools are fine.

| Output time | Action and framing |
| --- | --- |
| 0–5.5 s | Start on the product, follow the masked GitHub input and pan to Scan profile. |
| 5.5–8.5 s | Keep the scan animation. Reveal 21 repositories and 8 skills. |
| 8.5–13.3 s | Follow the language evidence scroll and move toward Jobs. |
| 13.3–17 s | Track the slider to 50%, then move to Find matches. |
| 17–23.6 s | Follow the results and land on Apply for the 92% match. |
| 23.6–26.5 s | Reveal the original Indeed listing. End before submission. |

## Verify and deliver

Decode the entire export. Check duration, frame pacing, audio sync and consecutive frames across each cut. Watch at normal speed for jitter, abrupt reversals and unreadable holds. Check small-screen legibility and privacy during fast movement. Confirm that no failed page flashes through and the edit accurately represents the outcome.

Keep the originals intact. Export a separate version and disclose any simulated pointer movement, reconstructed interactions, added audio or limitations.

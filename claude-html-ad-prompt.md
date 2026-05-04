# Claude HTML Ad Generation Prompt Template

Use this with Claude to produce AXON-compliant HTML ads. There are two versions depending on ad type.

---

## Which type do you need?

| | **Video SIP** | **Canvas SIP** |
|---|---|---|
| **Assets needed** | Portrait MP4 + Landscape MP4 | Individual images (background, product, badges, logo) |
| **Animation** | Embedded video loop | CSS/JS animated layout |
| **Best for** | Lifestyle, brand feel, motion-heavy | Product cards, infographics, carousels |

---

## Video SIP Prompt

```
I need you to build an AXON-compliant Video SIP HTML ad.

Use this exact template structure — do not deviate from it:
[paste contents of templates/video-sip-template.html here]

Fill in the following:
- Portrait MP4 base64: [attach portrait .mp4 file or paste base64]
- Landscape MP4 base64: [attach landscape .mp4 file or paste base64]
- Click-through URL: [URL]
- Video loop duration: [duration in seconds — check the file, e.g. 3.041667]

Requirements:
- All assets embedded as base64 — zero external network calls
- MRAID v2.0: use mraid.open(url) for click-through
- Handles extreme aspect ratios (>16:9) with padding compensation
- Autoplay, muted, loops seamlessly
- Single HTML file, max 5 MB

Output the complete HTML file only. No explanation.
```

---

## Canvas SIP Prompt

```
I need you to build an AXON-compliant Canvas SIP HTML ad using pure CSS and JavaScript animations.

## Reference Examples
Here are [N] HTML ads our team built manually. Study them carefully to match:
- Animation style and timing (entrances, loops, transitions)
- Layout quality and composition
- Overall production polish

[PASTE REFERENCE HTML AD #1 — full file contents]
---
[PASTE REFERENCE HTML AD #2 — full file contents]
---
[PASTE REFERENCE HTML AD #3 — full file contents]

## Assets
- Background image: [attach or describe — will be embedded as base64]
- Product image: [attach or describe]
- Logo: [attach or describe]
- Badge/seal image (if any): [attach or describe]
- Supporting images (if any): [attach or describe]

## Brand Details
- Brand name: [BRAND NAME]
- Brand colors: primary [HEX], secondary [HEX], accent [HEX]
- Font: [font name, or "use a clean sans-serif"]
- Headline: [headline copy]
- Subheadline (optional): [subheadline]
- CTA button text: [e.g. "Shop Now", "Learn More"]
- Click-through URL: [URL]

## Creative Type
[Choose one: product_card / product_grid / product_carousel / product_pop / product_infographic]

## Requirements

Technical (AXON compliance):
- Single .html file, max 5 MB
- All assets embedded as base64 — zero external network calls
- MRAID v2.0 support:
  - Wait for mraid.getState() before calling APIs
  - On MRAID "ready" event: initialize and show the ad
  - On "viewableChange" event: pause all animation when not viewable, resume when viewable
  - Use mraid.open(url) for click-through
  - Fall back to window.open(url, '_blank', 'noopener') if MRAID unavailable
- Works in both portrait and landscape orientations
- Audio muted by default (no sound unless user explicitly unmutes)
- Never auto-redirect — only navigate on user tap/click
- Debounce taps: ignore repeat events within 500ms

Animation (match the reference examples):
- Use CSS @keyframes + JavaScript timing (setTimeout/setInterval) for all animation
- Do NOT use any external libraries (no GSAP, no CreateJS, no jQuery)
- Entrance animations: elements slide/fade in on load (300–800ms delays, staggered)
- Idle loop: subtle motion continues after entrance (scale pulse, float, shimmer)
- All animations pause when ad is not viewable (MRAID viewableChange = false)
- Animation timing constants to use:
  - Entrance stagger: 500–800ms between elements
  - Idle loop duration: 2000–4000ms
  - Transition duration: 300–600ms
  - Carousel auto-advance (if applicable): 3000–5000ms per slide
  - CSS easing: cubic-bezier(0.25, 0.46, 0.45, 0.94) for smooth deceleration

Output the complete HTML file only. No explanation.
```

---

## Reference Example Selection Guide

Pick **3–5 of your best manually-built ads**. Aim for variety:
- At least one with entrance animations + idle loop
- At least one that matches the creative type you're building
- Your highest-quality work — these set Claude's quality bar

You don't need all your files — a small curated set is enough.

---

## Tips

- If animation quality isn't matching your references: *"The animation doesn't match the polish of reference #2. Revise to match its entrance timing and idle loop smoothness."*
- If file size is too large: *"The file is over 5MB. Re-encode the background image at lower quality and try again."*
- For Canvas SIPs, providing assets as separate files (not a single composed image) gives Claude more control over layout and animation
- Always validate output against the checklist in `creative-workflow.md`

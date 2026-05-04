# Claude HTML Ad Generation Prompt Template

Use this prompt with Claude to produce an AXON-compliant HTML ad from your animated video assets.

---

## How to Use

1. **Select 3–5 reference HTML ads** from your existing library (see selection guide below)
2. **Fill in the variables** in the prompt below
3. **Attach or paste** your portrait MP4 and landscape MP4 (as base64 or file attachments)
4. **Paste the reference HTML files** inline after the prompt
5. Run in Claude — it will output a complete, ready-to-deliver HTML file

---

## Reference Example Selection Guide

Pick **3–5 of your best manually-built ads** that you'd point to and say "this is the quality we want." Aim for variety:
- At least one with smooth transitions or animated reveals
- At least one product-focused creative
- At least one lifestyle or brand-feel creative

You don't need all your files — a small curated set is enough for Claude to learn the standard.

---

## Prompt Template

```
I need you to build an AXON-compliant HTML ad. I'm going to give you:
1. Reference examples of high-quality HTML ads our team has built manually — study these carefully for animation style, timing, transition quality, layout, and overall feel
2. A portrait MP4 and landscape MP4 video to embed
3. Brand and click-through details

---

## Reference HTML Ads (study these for quality and style)

[PASTE REFERENCE HTML AD #1 HERE — full file contents]

---

[PASTE REFERENCE HTML AD #2 HERE]

---

[PASTE REFERENCE HTML AD #3 HERE]

---

## Assets

- Portrait video (9:16): [ATTACH FILE or paste base64 data URI]
- Landscape video (16:9): [ATTACH FILE or paste base64 data URI]
- Brand name: [BRAND NAME]
- Click-through URL: [URL]

---

## Requirements

Build a single HTML file that meets ALL of these AXON requirements:

**Technical:**
- Single `.html` file, max 5 MB
- All assets embedded as base64 data URIs — zero external network calls
- MRAID v2.0 support: wait for `mraid.getState()` before calling APIs; use `mraid.open()` for click-through
- Provide a WebGL fallback UI if applicable

**Behavior:**
- Autoplay, loop, muted by default
- Switch between portrait and landscape video sources based on `window.innerWidth/Height`
- Use `requestAnimationFrame` to coalesce resize/orientation events
- Pause video and detach listeners when `document.visibilityState` is hidden; resume on visible
- Handle extreme aspect ratios with container size compensation

**Click handling:**
- Check `window.clickTag`, `window.clickTag1`, `window.clickthrough`, `window.clickThrough` in order
- Use `mraid.open(url)` if MRAID available, otherwise `window.open(url, '_blank', 'noopener')`
- Debounce taps — ignore repeated events within 500ms
- Never auto-redirect without user interaction

**Animation quality:**
- Match the animation style, timing curves, and overall production quality of the reference examples I provided
- The ad should feel like it belongs in the same family as those references

---

## Output

Return the complete HTML file. No explanation needed — just the code.
```

---

## Tips

- If Claude's output feels lower quality than your references, add: *"The animation quality in your output doesn't match the references. Please revise to match the smoothness and polish of reference #2."*
- If the file is too large, ask Claude to re-encode the base64 at a lower quality or trim the video length
- Always validate the output against the checklist in `creative-workflow.md` before delivery

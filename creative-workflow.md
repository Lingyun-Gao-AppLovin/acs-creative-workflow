# ACS Creative Workflow: AI-Assisted HTML Ad Production

A repeatable process for producing AXON-compliant HTML ads using AI tools.

---

## Two Ad Types

| Type | Description | Steps |
|---|---|---|
| **Video SIP** | Full-screen looping video, portrait + landscape | ChatGPT → Freepik/Runway → Claude |
| **Canvas SIP** | Animated layout with images, text, product cards | ChatGPT → Claude (no animation tool needed) |

> **Note:** Existing Canvas SIPs in the library (Wild Alaskan, PrimalQueen) were built with Adobe Animate. The AI workflow uses pure CSS/JS animations instead — equally polished, no Animate license needed.

---

## Video SIP Workflow

### Step 1 — Generate images with ChatGPT
See `chatgpt-image-prompt.md`.

- Generate both **portrait (9:16)** and **landscape (16:9)** versions
- Download the best 1–2 images per orientation

### Step 2 — Animate with Freepik / Runway / Krea
- Upload portrait image → animate → export MP4 portrait (9:16), **under ~2 MB**
- Upload landscape image → animate → export MP4 landscape (16:9), **under ~2 MB**
- Keep motion subtle: parallax, gentle zoom, soft reveal — avoids jarring cuts since video loops
- Make sure start and end of the clip blend seamlessly

### Step 3 — Build HTML ad with Claude
See `claude-html-ad-prompt.md` → **Video SIP** section.

- Provide portrait MP4 + landscape MP4
- Claude embeds them in the video SIP template
- Output is a single AXON-compliant HTML file

---

## Canvas SIP Workflow

### Step 1 — Generate image assets with ChatGPT
See `chatgpt-image-prompt.md`.

- Generate individual assets: **background, product image, badge/seal, supporting images**
- No need for portrait/landscape versions separately — Claude handles layout responsively
- Also ask ChatGPT to generate a **logo version** on transparent background if brand doesn't have one

### Step 2 — Build HTML ad with Claude
See `claude-html-ad-prompt.md` → **Canvas SIP** section.

- Provide individual image assets (not a single composed image)
- Provide brand colors, font preference, headline copy, CTA text, click-through URL
- Claude creates a fully animated layout with CSS/JS animations
- Output is a single AXON-compliant HTML file

---

## AXON Technical Requirements

| Requirement | Rule |
|---|---|
| File format | Single `.html` file |
| Max file size | 5 MB |
| External resources | Not allowed — everything embedded as base64 |
| MRAID | MRAID v2.0; use `mraid.open()` for clicks |
| Orientation | Must work in portrait and landscape |
| Audio | Muted by default; unmute on user interaction only |
| Auto-redirect | Never redirect without user tap/click |

Full spec: https://support.axon.ai/en/growth/promoting-your-apps/creatives/best-practices-and-guidelines

---

## Validation Checklist

Before delivering any HTML ad:

- [ ] File size < 5 MB
- [ ] No external URLs (search file for `http` — should only appear inside `data:` URIs)
- [ ] Opens in Chrome — portrait and landscape both look correct
- [ ] Video autoplays, loops, is muted (Video SIP)
- [ ] Animations play smoothly, loop cleanly (Canvas SIP)
- [ ] Tapping/clicking triggers navigation (test by replacing click URL with a real one)
- [ ] Test on [AppLovin Playable Preview](https://p.applov.in/playablePreview)

---

## Future: Bot Integration

Once validated, wire into the ACS request bot:
- Slack command `/make-creative` reads the request row, fetches brand assets from Google Drive, and triggers this pipeline automatically.

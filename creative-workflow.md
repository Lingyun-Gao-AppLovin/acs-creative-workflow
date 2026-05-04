# ACS Creative Workflow: AI-Assisted HTML Ad Production

A repeatable 3-step process for producing AXON-compliant HTML ads using AI tools.

---

## Overview

```
Step 1: ChatGPT → Generate images from brand references
Step 2: Freepik (or Runway/Krea) → Animate images into MP4 videos
Step 3: Claude → Package assets into AXON-standard HTML ad
```

---

## Step 1 — Image Generation with ChatGPT

**Goal:** Generate high-quality ad images from brand references or landing pages.

**Tool:** ChatGPT (GPT-4o with image generation)

**How to use:**
1. Open `chatgpt-image-prompt.md` and fill in the brand/creative details
2. Paste the completed prompt into ChatGPT
3. Share the brand's landing page URL or describe the product/brand in the prompt
4. Generate both **portrait (9:16)** and **landscape (16:9)** versions
5. Download the best 2–3 variations per orientation

**Tips:**
- Ask for multiple variations and pick the strongest
- Request "no text overlays" — text will be added in the HTML layer if needed
- If the brand has specific colors/fonts, describe them explicitly

---

## Step 2 — Animation with Freepik / Runway / Krea

**Goal:** Add motion to the static images, export as MP4.

**Recommended tools:**
- [Freepik AI Video](https://www.freepik.com/ai/video) — easiest for image-to-video
- [Runway Gen-3](https://runwayml.com/) — higher quality, more control
- [Krea](https://www.krea.ai/) — good for subtle animations

**How to use:**
1. Upload your best portrait image → animate → export as MP4 (portrait, 9:16)
2. Upload your best landscape image → animate → export as MP4 (landscape, 16:9)
3. Keep each MP4 **under ~2 MB** to stay within AXON's 5 MB file limit

**Animation style guidance:**
- Subtle motion works better than heavy animation in ad contexts
- Smooth parallax, gentle zoom, or element reveals perform well
- Avoid jarring cuts — the video loops, so make sure start/end blend

---

## Step 3 — HTML Ad Generation with Claude

**Goal:** Package the animated videos into a single AXON-compliant HTML ad file.

**Tool:** Claude (claude.ai or Claude Code)

**How to use:**
1. Open `claude-html-ad-prompt.md`
2. Paste 3–5 of your best manually-built reference HTML ads into the prompt (see selection guide below)
3. Provide the portrait MP4 and landscape MP4 (attach files or provide base64)
4. Fill in: brand name, click-through URL
5. Run the prompt — Claude will output a complete HTML file

**Reference example selection guide:**
- Pick **3–5 ads** from your existing library that represent your quality bar
- Aim for variety: one with transitions/reveals, one product-focused, one lifestyle
- These teach Claude the animation style, timing, and layout you expect
- You don't need all hundreds — a small curated set is enough

**Validation checklist before delivery:**
- [ ] File size < 5 MB
- [ ] No external URLs (no `http://` or `https://` except inside `data:` URIs)
- [ ] Opens correctly in Chrome — portrait and landscape both display
- [ ] Video autoplays, loops, is muted by default
- [ ] Tapping/clicking triggers navigation (not auto-redirect)
- [ ] Test on [AppLovin Playable Preview](https://p.applov.in/playablePreview)

---

## AXON Technical Requirements Summary

| Requirement | Rule |
|---|---|
| File format | Single `.html` file |
| Max file size | 5 MB |
| External resources | Not allowed — everything must be base64 embedded |
| MRAID | Must support MRAID v2.0; use `mraid.open()` for clicks |
| Orientation | Must work in both portrait and landscape |
| Audio | Muted by default; only unmute on user interaction |
| Auto-redirect | Never redirect without user tap/click |
| Timer | Must start only after first user interaction |

Full spec: https://support.axon.ai/en/growth/promoting-your-apps/creatives/best-practices-and-guidelines

---

## Future: Bot Integration

Once this workflow is validated, it can be wired into the ACS request bot:
- Slack command `/make-creative` triggers the pipeline automatically
- Bot reads brand assets from Google Drive
- Bot generates and uploads the HTML ad to the request row

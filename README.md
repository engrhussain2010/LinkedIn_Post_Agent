# AI LinkedIn Post-Agent 7.3 — Scientific Continuation Design

Replace `app.py` in your existing GitHub repository and reboot Streamlit. Python and Linux dependencies are unchanged from 7.1. All 15 modules and the one-click Auto Post-Agent remain available.

## What changed from 7.1

- Page 1 retains the integrated, full-canvas editorial style, with reduced shading on the artwork side.
- Page 2 onward uses a protected top-right detail of the original artwork. Text and uploaded logos cannot cover the inset. Highlights are displayed on page 1 only, giving subsequent pages more room for information.
- Continuation-page artwork framing offers Upper-right subject (default), Center subject, and Whole original artwork. These are local crops or a contained image; the app does not perform object segmentation or recreate the device. If the model placed the subject elsewhere, choose Whole original artwork or regenerate with a more precise visual brief.
- Scientific journal illustration is automatically selected for research, technology and educational posters. Generated illustrations are conceptual, not measured data.
- FLUX.2 Klein 4B is the economical default. Try 9B for important final artwork. No additional API calls are made for continuation pages or crop changes.

## Existing Streamlit Secrets

```toml
GROQ_API_KEY = "your_actual_groq_key"
CLOUDFLARE_API_TOKEN = "your_actual_cloudflare_token"
CLOUDFLARE_ACCOUNT_ID = "your_actual_32_character_account_id"
```

No new keys or LinkedIn connection are needed. Do not commit secrets. Keep the app private to protect API quota. The 20-attempt session limit is not an account-wide spending cap; monitor Workers AI usage and stay on the free plan if avoiding charges.

## Recommended workflow

1. Open Auto Post-Agent; enter a topic and verified source details.
2. Keep Complete optimization and Automatic selection (or Professional information poster).
3. Select FLUX.2 Klein 4B in the sidebar, or choose FLUX.2 Klein 9B for an alternative model with considerably higher quota consumption. FLUX.1 Schnell remains available, with its adjustable step count. FLUX.2 has fixed four-step inference; dimensions are requested via multipart form data.
4. Generate. The visual brief uses the supplied headline and short subtitle, selected category, aspect ratio and art direction. The default canvas is landscape HD, 1920 x 1080; FLUX.2 requests native artwork 1536 x 864 for that canvas. The full-canvas artwork is composed with a dark contrast gradient, larger headline, accent highlights, editorial columns and readable text. Portrait, square and other sizes remain available.
5. Expand Creative direction and image prompt to choose a style or customize the prompt. Click Regenerate AI artwork to apply changes without generating the text again. Changing dimensions or editing poster text redraws locally; it does not automatically request new artwork. Previous artwork is clearly identified if its settings differ.
6. Review facts, typography, QR code and the image for visual accuracy. Download PNG/JPG or the complete ZIP. Publish manually.

Images are illustrations, not evidence or actual experimental data. The factual text is locally typeset from editable poster fields; the AI content is a summary, so verify it against the original source. The full post is retained separately. Dense landscape content paginates; if a landscape item cannot fit at readable size, the app falls back to portrait and explicitly reports the change. Reference uploads remain palette inspiration. Native source image dimensions and export resolution are different. No additional cost for local rendering, but Cloudflare inference and Groq requests consume provider quota. Cloudflare receives the visual prompt (title, short subtitle and instructions), not uploaded assets or the full source document. Do not send confidential material.

## Local verification

`python -m unittest test_cloudflare -v`: 13 offline tests, including 40 short-content template/size combinations, both FLUX.2 multipart payloads, FLUX.1 JSON and binary decoding, aspect-aware creative briefs, unobstructed continuation inset pixel comparisons across three formats and all three framing options, dense-layout fallback, invalid responses, authentication and quota errors. `python -m py_compile app.py` passes. All API tests use simulated responses, not user credentials. Live image quality, Cloudflare model availability on your account, actual inference, Groq and full Streamlit interaction remain unverified.

Official references:
- https://developers.cloudflare.com/workers-ai/models/flux-1-schnell/
- https://developers.cloudflare.com/changelog/post/2026-01-15-flux-2-klein-4b-workers-ai/
- https://developers.cloudflare.com/workers-ai/models/flux-2-klein-9b/
- https://developers.cloudflare.com/workers-ai/platform/pricing/


Version 7.5 update: continuation pages now reuse the first page's scientific device as a large right-side background element instead of a small inset.


Version 7.5 update: continuation pages now reuse the first page's device as a borderless top-right image, matching the user's requested professional layout.

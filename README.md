# AI LinkedIn Post-Agent 7.2 — Scientific Editorial / Protected Artwork

Replace `app.py` in the existing GitHub repository, commit and reboot Streamlit. Dependencies and the three existing Secrets are unchanged. All 15 modules, automatic content optimization and manual LinkedIn publishing remain available.

```toml
GROQ_API_KEY = "your_actual_groq_key"
CLOUDFLARE_API_TOKEN = "your_actual_cloudflare_token"
CLOUDFLARE_ACCOUNT_ID = "your_actual_32_character_account_id"
```

## What's new

- Scientific editorial split composition: a light, high-contrast reading surface, bold headline, compact measured metric strip, scientific section icons, restrained accent colors, thin separators and source/QR footer.
- Every non-minimalist poster page has a protected artwork zone, including all continuation pages. Landscape uses a full-height 41%-width illustration zone; portrait and square use a 26%-height illustration zone. No typography, overlays, QR codes or panels can obscure the zone. The complete source illustration is contained without cropping; mismatched aspect ratios are extended with a softened copy. All pages reuse the same artwork without additional API calls.
- New FLUX.2 image requests match the artwork zone's aspect ratio, not the entire poster. The default automatic art direction for research and education is Scientific journal illustration. A centered conceptual subject, precise plausible geometry, realistic materials and restrained illumination replace the previous request for dark text-safe space. Uploaded experimental figures remain preferable to generated artwork for scientific evidence.
- Long bullets reflow across continuation pages at readable sizes; headings repeat where necessary, and the subtitle and metric strip appear on the first page. Existing editable content, source links, photo/logo uploads, QR, image downloads and ZIP export are retained. Dense content can require more pages than before; an existing landscape-to-portrait fallback is retained when a layout cannot fit. Extremely long content may still hit the 12-page or field limits.

## Suggested settings

Use Auto Post-Agent, Complete optimization, Professional information poster, AI-generated artwork, Landscape HD (1920 x 1080), Detailed information density, and Scientific journal illustration (automatic for research). Use FLUX.2 Klein 4B for previews and frequent posts; try FLUX.2 Klein 9B for important final artwork (higher quota consumption). FLUX.1 Schnell remains available as the economical option. No live comparative quality test was performed. Choose Regenerate AI artwork after selecting another model. Editing text, changing poster size and exporting do not call the image API again. An older image may be shown until explicitly regenerated.

The Cloudflare free allocation is 10,000 Neurons per day across Workers AI, subject to account limits and provider pricing. The existing 20-attempt session limit is not an account-wide spending cap. Keep the app private, monitor provider usage, and use the free plan to avoid paid overages. Never commit credentials. The creative prompt includes the headline and short subtitle; don't send confidential information. Generated illustrations are conceptual, not verified experimental data or evidence. Review scientific fidelity, source facts and usage rights before publishing.

## Verification

`python -m unittest test_cloudflare -v` — 13 offline tests passed: 40 short-content template/size combinations, all native art aspect ratios, exact protected artwork pixels across multi-page outputs in all five formats, long-bullet preservation, simulated Cloudflare request/response formatting and errors, pagination and fallback. Python syntax checked. A synthetic artwork layout preview was inspected locally. No user credentials were used; live Cloudflare/Groq requests and the complete Streamlit UI remain unverified.

References:
- https://developers.cloudflare.com/workers-ai/models/flux-2-klein-9b/
- https://developers.cloudflare.com/changelog/post/2026-01-15-flux-2-klein-4b-workers-ai/
- https://developers.cloudflare.com/workers-ai/platform/pricing/

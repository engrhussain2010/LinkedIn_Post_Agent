# AI LinkedIn Post-Agent 7.6.0 — Scientific Announcement Edition

Replace `app.py` in your existing GitHub repository and reboot your Streamlit application. `requirements.txt` and `packages.txt` are unchanged. All 15 modules remain available.

## Main changes

- The original AI-generated illustration is the first image shown in the interface. It is not the completed poster. Every finished poster page (including page 1 and page 2) now uses the same original artwork region, aligned at the actual upper-right of the canvas. The left header and the content below have separate reserved space.
- The default device crop uses the rightmost 48% of the original image, across its full height. It preserves the aspect ratio, uses soft perimeter blending, and adds no image border, frame or shadow. The central pixels remain unobstructed.
- Choose Right-side device, Centered device, Whole original artwork, or Custom device crop if the source object is not positioned as expected. For Custom device crop, adjust the horizontal and vertical percentage ranges. All pages update locally without another API request. This is a crop, not automatic object segmentation; the original artwork may itself contain text or framing, so adjust the crop or regenerate if needed.
- The upper-left research announcement heading now uses source-aware labels (e.g. Journal Paper Published, Conference Paper Presented, Conference Paper Published, Journal Paper Accepted, Experimental Work Demonstrated). When status is unclear, a neutral research heading is used. You can override it in the Research / announcement heading menu; choose a factual status only.
- The main title, overview, publication details, results, dates and other supplied information remain editable. Scientific artwork is illustrative, not measured data or experimental evidence.
- Long content paginates; the same top-right artwork is protected on every page. Extremely dense landscape content can fall back to portrait with a notice.

## Existing secrets

```toml
GROQ_API_KEY = "your_actual_groq_key"
CLOUDFLARE_API_TOKEN = "your_actual_cloudflare_token"
CLOUDFLARE_ACCOUNT_ID = "your_actual_32_character_account_id"
```

No new credentials or LinkedIn account connection. Do not commit secrets. Keep the application private to prevent unwanted API use. The 20-request session limit is not an account-wide spending cap. Monitor Cloudflare usage and pricing.

## Recommended workflow

Use Auto Post-Agent, Complete optimization or Advanced professional optimization, and Professional information poster. Use FLUX.2 Klein 4B for everyday artwork or try 9B for final artwork with a higher quota requirement. The scientific journal illustration direction is available. Select a format, verify the announcement heading and factual source information, and choose device framing. Regenerate artwork only if desired. Download PNG/JPG or the complete ZIP; publish manually.

## Verification

`python -m py_compile app.py` and `python -m unittest test_cloudflare -v` passed: 15 offline tests including 40 template/size combinations, matching unobstructed top-right artwork on all rendered pages, custom crop validation, status label inference, image response decoding, error handling, and simulated Cloudflare API formats. Live Groq and Cloudflare calls and full Streamlit UI interaction were not tested. Verify all source facts and the scientific depiction before posting.


Version 7.7 update: each poster page now combines a broad right-side background image (V7.5 style) with a separate borderless top-right crop containing only the scientific device from the first generated artwork.

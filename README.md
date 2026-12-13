# AI LinkedIn Post-Agent 8.0.0

## Final scientific design edition

This is an upgrade of 7.9, not a replacement of the 15 existing tools. The Auto Post-Agent remains the default workspace; navigation is arranged in two rows on desktop. LinkedIn authentication and automatic publishing are not included.

## 1. Deploy on your existing Streamlit Community Cloud application

Before replacing your code, download any important drafts or images from the existing application. Old versions cannot export the new editable project JSON format.

1. In the existing GitHub repository, replace `app.py`, `requirements.txt` and `packages.txt` using these files. The two dependency files are unchanged from 7.9; only `app.py` needs replacing if they are already up to date.
2. Commit the changes in the branch used by Streamlit. No new app or repository is needed. Do not upload the samples or tests to the deployed repository unless you specifically want them there.
3. Community Cloud monitors GitHub commits. Wait for the build in your own dashboard to complete, then check the application header for **Version 8.0.0**. Normally no manual reboot is necessary. If deployment fails, inspect the Streamlit app logs and confirm the repository branch, entry point and dependencies.
4. Keep existing Streamlit Secrets unchanged. Never commit a `.streamlit/secrets.toml` file or real credentials to GitHub.

```toml
GROQ_API_KEY = "your_existing_groq_key"
CLOUDFLARE_API_TOKEN = "your_existing_cloudflare_token"
CLOUDFLARE_ACCOUNT_ID = "your_existing_account_id"
```

No Supadata key, new API, LinkedIn connection or paid subscription is required by the application. Provider quotas and paid-plan charges still apply. Keep your deployment private if other people must not consume your quota. The 20-image-attempt guard is per session, not an account-wide spending cap.

## 2. Recommended first use

- AI Auto Post-Agent → enter the topic and verified supporting facts → Complete optimization.
- Visual content: Automatic selection (professional poster).
- Image model: Automatic — economical (FLUX.2 Klein 4B). Choose FLUX.2 Klein 9B manually for important final visuals if your quota permits. FLUX.1 Schnell remains available.
- Art direction: Scientific journal illustration for scientific and engineering topics. Automatic selects a relevant direction; default generation targets one object on a uniform background rather than an entire poster.
- Poster format: suggested according to the amount of information; portrait for detailed content, landscape for shorter content. Manual selection remains available.
- Background illustration strength: 40% is the default. Increase to around 50% for stronger visibility if readability remains good.

Use the **Scientific object extraction — inspect or refine** section. The raw Cloudflare artwork and transparent cutout are separate outputs. Inspect the checkerboard preview for stray lettering, unwanted background, clipped components or distorted equipment. If necessary, choose **Custom device crop** and adjust the two percentage sliders; the source-region preview and automatic extraction will update locally. Alternatively upload your own cleaned transparent PNG. The **Omit artwork until reviewed** checkbox prevents an unsuitable cutout from being used. Remove a saved/manual cutout to resume automatic extraction.

The final poster uses the *same transparent cutout* twice: a borderless, unobstructed top-right foreground and a larger translucent background. No complete raw image is pasted behind or beside the poster text. If a reliable-looking candidate cannot be extracted, the raw image is omitted instead of pasted in as a rectangle. Automatic segmentation is best effort and does not certify scientific accuracy or complete text removal. Generated devices are conceptual illustrations, not photographs of the real experimental apparatus.

## 3. Refresh and restore without spending API quota

- Change poster text, artwork framing, size or background strength and the preview redraws locally. **Refresh poster preview (no API calls)** clears the derived render. **Refine / recompute object extraction (no API calls)** reruns segmentation. **Regenerate AI artwork** explicitly makes one image request. **Generate complete optimized post** is only needed for a new text-generation run.
- Application version changes invalidate derived render and extraction caches while retaining the existing session's draft and original artwork where the session survives.
- A browser refresh, server restart or dependency redeploy can reset Streamlit session state. V8 now offers **Save editable project (JSON)** in the Auto Post-Agent output. Save this before updates or browser refreshes. Restore from **Restore a saved Auto Post-Agent project (no API calls)** near the top of the app. The complete content ZIP includes this JSON when it fits the 32 MB project limit.
- The project contains the completed Auto Post-Agent draft, source information, SEO result, poster edits, artwork, cutout and relevant assets/settings. It does not include credentials, unrelated History, or incomplete optimization jobs. Store project files privately if they contain unpublished or personal information. Import accepts only validated JSON; no pickle or executable content.
- If changing the source or AI settings, the last completed result stays available until explicitly replaced with a new generation. Changed design-only settings redraw the poster without new API calls. Edited written posts invalidate stale scores and use full-text graphic export unless separately updating the poster content.

## 4. Export formats

Written posts: TXT, Markdown, DOCX. Poster: PNG, JPG, multi-page PDF, poster content JSON, suggested image description and ZIP. Transparent object: PNG. Original AI artwork: JPG. Complete package: post, SEO report (if not stale), hashtags, generated graphics, review notes and restorable project where possible. Source links and DOI details are user-provided; the app does not independently verify publications or live hashtag popularity.

## 5. Actual offline examples

`samples/portrait_01.png` and `samples/portrait_02.png` are the actual V8 renderer's two portrait pages. `samples/landscape_*.png` are the corresponding landscape pages (more pages can be necessary to retain legible information). `samples/scientific_object.png` is the transparent cutout; `samples/cutout_preview.png` shows its edges against a checkerboard.

The sample equipment is extracted from a cropped excerpt of the screenshot provided in the conversation, not a newly generated Cloudflare image or an actual experimental photograph. The sample uses a manually selected region excluding the user's red annotation and unwanted lettering before local foreground segmentation. A residual floor shadow remains beneath the equipment. The example facts are based on the supplied screenshots and have not been independently verified. Do not treat the samples as publication-ready verified research content. They demonstrate layout and rendering only.

To regenerate the examples locally after installing dependencies: `python generate_samples.py`.

## 6. Verification

Run `python -m unittest test_cloudflare test_v8 -v` from this directory after installing the dependencies. The 28 offline tests passed in the preparation environment, including 40 template/size combinations with actual transparent subjects; identical foreground placement across pages; independent background opacity; synthetic detached-lettering removal; the screenshot crop; academic labels; mock Cloudflare responses; mock Groq workflows including interruption recovery; exports; project round-trip; and all 15 idle navigation screens through a lightweight mocked widget harness. This harness is not a substitute for a real Streamlit browser test. Actual portrait outputs and their cutout were visually inspected.

Live Streamlit execution and API generation with the user's credentials could not be verified: Streamlit and Groq were unavailable in the local test environment and package installation was blocked. No real credentials were used. Scientific fidelity, perfect object separation, actual image quality, and hashtag reach are not guaranteed. Long content may require additional pages or portrait fallback; poster previews are subject to the bounded layout and image-size limits shown in the app.

## 7. Official provider references

- Streamlit Community Cloud: https://docs.streamlit.io/deploy/streamlit-community-cloud/manage-your-app/edit-your-app
- Cloudflare FLUX.2 Klein 4B: https://developers.cloudflare.com/workers-ai/models/flux-2-klein-4b/
- Cloudflare FLUX.2 Klein 9B: https://developers.cloudflare.com/workers-ai/models/flux-2-klein-9b/
- Cloudflare model pricing: https://developers.cloudflare.com/workers-ai/platform/pricing/

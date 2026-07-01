# Chesham Taxis — Mobile Onboarding (web app)

A self-contained, interactive **mobile web app** mirroring Uber's web onboarding flow,
reskinned to **Chesham Taxis** (Buckinghamshire, UK). Built 2026-07-01.

Colours match the Chesham Taxis brand: forest-green `#1a6f31` primary + terracotta-red
`#df4510` accent, flat "Uber-clean" light theme, Plus Jakarta Sans + Inter.

## Run it
No build step. Just open `index.html` in a browser (mobile view / narrow window looks best):

```bash
open index.html
# or serve it:
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Deploy (GitHub Pages)
Push these three files to a repo and enable Pages on the branch root — that's it.
Everything is static; maps and fonts load from public CDNs (no API keys).

## The flow (clicks through end-to-end)
`landing → auth (phone/email) → OTP → add mobile (optional) → name → terms → account/ride home`

- **Sign up / See prices** → full onboarding wizard
- **OTP demo code: `1234`** (any other 4 digits shows the "incorrect" state)
- **Blocked-number demo:** enter all-zeros (e.g. `0000`) at auth to see the "blocked" error
- Empty auth submit shows the "Please enter…" error
- Maps are **live and keyless** (Leaflet + CARTO/OpenStreetMap tiles), centred on Chesham
- Tap **"Prototype · restart"** (bottom) to reset the flow

## Files
- `index.html` — all screens as sections (single-page app shell)
- `styles.css` — brand tokens + flat components + screen transitions
- `app.js` — flow state machine, form validation/states, Leaflet maps

## Notes
- This is a **standalone prototype**, separate from the production `chesham-taxis`
  Next.js app. Backend/auth are simulated (no real SMS/OTP/accounts).
- Originally intended to be generated in Google Stitch 3.1; the Stitch screen-generation
  endpoint kept timing out, so the app was hand-built to the same Chesham design tokens.
  The themed Stitch project still exists (`projects/8155789218870101980`) for later use.

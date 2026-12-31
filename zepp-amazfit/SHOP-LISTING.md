# Zepp App Store (Amazfit): Crossly Shop

The buyer watch app. The seller watch app, Crossly, is in [LISTING.md](LISTING.md); the two are separate store
entries with separate appIds.

**Status on 2026-12-31: not submitted. Package `crossly-shop-zepp-v0.1.2.zab` (appId `1145494`), screenshots and the review
note are ready; the release form is filled in the browser and waits for a person to press Submit for Review** (that
press accepts the Zepp Open Platform Service Agreement). The console has no "save draft":
`repro/_zepp_fill_release.mjs shop` fills the form again. Console record:
<https://console.zepp.com/#/service/app/audit/form/create/app?id=17505>. Release:
<https://github.com/crossly-dev/crossly-shop-zepp/releases/tag/v0.1.2>.

Why 0.1.2 and not 0.1.0: run in the Zepp OS Simulator for the first time, the app did not start (the bundled ZML
library used newer JavaScript than the watch reads; fixed in 0.1.1 by lowering it to ES2018 at build time), and the
demo build's screen stayed empty (a redraw in the moment the page is built; fixed in 0.1.2).

Form values: Service Category `General`; App Classification `Lifestyle` (there is no Shopping); Distribution `Selected Countries or Regions`: United States; Pricing `Free`; App Permissions `Connect to the network`; third party SDKs `No`; full music tracks `No`.

## Screenshots

Real output of the Zepp OS Simulator 2.1.4 running the `v0.1.2` demo build (`node scripts/demo.mjs on`: sample data,
no customer data, no other company's product names), taken with the simulator's own Screenshot function on Balance
v2.0.0 (round, 480 x 480) and Active v2.1.1 (square, 390 x 450), then scaled to the store's 360 x 360 by
`zepp_export` (round: whole picture; square: 360 high, centred on a transparent canvas). Nothing is drawn or
retouched. To open a list screen without touching the emulator, that page was listed first in a local, uncommitted
copy of `app.json`; the page code and the data are the released demo build.

| File | Screen | Shape |
| --- | --- | --- |
| `assets/shop-round-1-today.png` | Today | round |
| `assets/shop-round-2-orders.png` | Orders | round |
| `assets/shop-round-3-offers.png` | Offers | round |
| `assets/shop-round-4-drops.png` | Price drops | round |
| `assets/shop-square-1-today.png` | Today | square |
| `assets/shop-square-2-orders.png` | Orders | square |
| `assets/shop-square-3-offers.png` | Offers | square |
| `assets/shop-square-4-drops.png` | Price drops | square |

The app has run in the simulator only, never on a watch.

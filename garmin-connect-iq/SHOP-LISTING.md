# Garmin Connect IQ Store: Crossly Shop (the buyer's watch app)

**Status on 2026-12-30: not submitted. The developer account exists (display name Crossly), the route the app
reads is live (`GET https://crossly.net/api/v1/buyer/glance` answers 401 without a token), the package is built
and signed, and the upload form is one press from step 2.** Three things are open:

1. The upload page says "By submitting this app, you agree to our Developer License Agreement and Terms of Use."
   Pressing **Continue** there is that acceptance, so a person presses it.
2. The review note needs a read-only demo buyer token. None exists yet.
3. **The hero image must be remade.** `assets/shop-hero-1440x720.png` was composed from two Today screens that
   name another company's product. Do not upload it. The screenshots below are new and clean.

Done: the developer key of Crossly for Garmin is also the secret `GARMIN_DEVELOPER_KEY` of this app's repository,
tag `v1.0.0` pushed, `crossly-shop-garmin-1.0.0.iq` built by the Release workflow
(<https://github.com/crossly-dev/crossly-shop-garmin/releases/tag/v1.0.0>).

This is a **second, separate store entry**, next to Crossly for Garmin (the seller's app, [LISTING.md](LISTING.md)):
its own app id, its own title, its own package. The same developer account and the same developer key serve both.

App source: <https://github.com/crossly-dev/crossly-shop-garmin>. Its
[STORE.md](https://github.com/crossly-dev/crossly-shop-garmin/blob/main/STORE.md) has the full submission steps.

Upload page: <https://apps.garmin.com/en-US/developer/upload>.

| | |
| --- | --- |
| App id (in `manifest.xml`, never changes) | `74884166-f064-4e62-a9b8-048297d23dd4` |
| Package | `crossly-shop-garmin-1.0.0.iq` (73 watches) |
| Sign-in on the watch | A Crossly Personal Access Token with the four buyer read permissions, pasted in the app's settings in the Connect IQ app |

## What is left, in order

1. **Crossly:** put `GET /api/v1/buyer/glance` live, then run the hand checklist of the app repository's TESTING.md
   with a real token.
2. **Owner:** sign in at <https://apps.garmin.com/en-US/developer/upload> with a Garmin account that belongs to
   Crossly and accept the Connect IQ developer agreement. Free. (One account for both watch apps.)
3. Generate the developer key once (or reuse the seller app's), keep a backup outside the repository, and store it
   as the Actions secret `GARMIN_DEVELOPER_KEY` of `crossly-dev/crossly-shop-garmin`. The app is tied to this key
   for good.
4. Push tag `v1.0.0`. The `Release` workflow builds the signed `crossly-shop-garmin-1.0.0.iq` and attaches it to a
   GitHub release.
5. Upload the `.iq` as a **new app** (not as an update of Crossly), fill in the fields below, add the review note
   with a read-only demo token, submit.

## Form fields

| Field | Value |
| --- | --- |
| Title | `Crossly Shop` |
| Description | The description in the app repository's STORE.md |
| What's new | `First release: Today, orders on the way, offers waiting on you, price drops, unread messages and a glance.` |
| Category | The closest shopping or lifestyle category the form offers, else productivity |
| Price | Free, no payments |
| Languages | English |
| Privacy policy URL | https://crossly.net/privacy |
| Support | support@crossly.net |
| Source code URL | https://github.com/crossly-dev/crossly-shop-garmin |
| Permissions shown | Communications (web requests through the phone), Background (refreshes the glance about every 15 minutes) |

Review note:

```
This app needs a Crossly account. For review, open the app settings in the Connect IQ app and paste the read-only
demo token given below. The watch then shows the orders on the way, the offers waiting, the price drops and the
unread messages count of a demo shopper. The app only reads data: nothing can be bought or paid from the watch.
```

The demo token must be a read-only Personal Access Token of a demo buyer account, with the permissions
`buyer:orders:read`, `buyer:offers:read`, `buyer:wishlist:read` and `buyer:profile:read`. It is created by the
owner at submission time and deleted after approval. It is never written in this repository.

## Assets

| Asset | Requirement | File |
| --- | --- | --- |
| Store icon | 500 x 500 PNG | `assets/shop-icon-500.png` (the Crossly Shop mark, as on the phone app) |
| Hero image | 1440 x 720 | `assets/shop-hero-1440x720.png` |
| Screenshots | At least one, PNG | `assets/shop-screenshot-*.png` (see the list below) |

| File | Screen | Watch |
| --- | --- | --- |
| `shop-screenshot-glance-venu3.png` | The glance | Venu 3 |
| `shop-screenshot-today-venu3.png` | Today | Venu 3 |
| `shop-screenshot-today-fenix7.png` | Today | fēnix 7 |
| `shop-screenshot-today-venusq2.png` | Today | Venu Sq 2 |
| `shop-screenshot-sections-venu3.png` | The four sections | Venu 3 |
| `shop-screenshot-orders-fenix7.png` | Orders | fēnix 7 |
| `shop-screenshot-order-fenix7.png` | One order | fēnix 7 |
| `shop-screenshot-offers-venu3.png` | Offers | Venu 3 |
| `shop-screenshot-offer-venusq2.png` | One offer | Venu Sq 2 |
| `shop-screenshot-price-drops-venusq2.png` | Price drops | Venu Sq 2 |
| `shop-screenshot-price-drop-fenix7.png` | One price drop | fēnix 7 |

The screenshots are real output of Garmin's simulator running the app's demo build, taken and cut out by the
repository's CI: run [52889090519](https://github.com/crossly-dev/crossly-shop-garmin/actions/runs/52889090519) of
commit `8907d5e`, folder `screens/store` of artifact `screens-<commit>`. Each file is the device picture cut
out of the simulator window's capture and saved with a 256 colour palette (each under 150 KB); nothing is drawn or
retouched. The demo build shows the "busy account" example of the api's contract with plain item titles in place
of the brand names (`fixtures/demo-titles.json` in the app repository): sample data, no customer data, no other
company's product names. The hero image predates that change and still shows a brand name: remake it from
`shop-screenshot-today-venu3.png` and `shop-screenshot-today-venusq2.png` before it is used. The store icon is
the phone app's icon, scaled to 500 x 500.

The same artifact also holds Today after a failed refresh ("Not updated"), the screens of a token with one
permission, an empty account and Not connected, on four watches (fēnix 7, Venu 3, Venu Sq 2, Forerunner 255S).

Review: Garmin says usually within 72 hours.

The app has run in Garmin's simulator only, never on a watch, and has never loaded a real answer with a token.

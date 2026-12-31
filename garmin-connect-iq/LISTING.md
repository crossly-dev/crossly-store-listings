# Garmin Connect IQ Store

**Status on 2026-12-30: not submitted. The developer account exists (display name Crossly), the package is built
and signed, and the upload form is one press from step 2.** Two things are open:

1. The upload page says "By submitting this app, you agree to our Developer License Agreement and Terms of Use."
   Pressing **Continue** there is that acceptance, so a person presses it. The agreement text as read on
   2026-12-30 is saved outside this repository (`scratch/altstores/agreements/garmin-connect-iq-2026-12-30.txt`).
2. The review note needs a read-only demo token. None exists yet.

Done: developer key generated (kept outside every repository, and set as the secret `GARMIN_DEVELOPER_KEY` of
both watch app repositories: the same key signs Crossly and Crossly Shop, for good), tag `v1.0.0` pushed,
`crossly-garmin-1.0.0.iq` built by the Release workflow
(<https://github.com/crossly-dev/crossly-garmin/releases/tag/v1.0.0>).

App source: <https://github.com/crossly-dev/crossly-garmin>. Its
[STORE.md](https://github.com/crossly-dev/crossly-garmin/blob/main/STORE.md) has the full submission steps.

Upload page: <https://apps.garmin.com/en-US/developer/upload>.

## What is left, in order

1. **Owner:** sign in at <https://apps.garmin.com/en-US/developer/upload> with a Garmin account that belongs to
   Crossly and accept the Connect IQ developer agreement. Free.
2. Generate the developer key once, keep a backup outside the repository, and store it as the Actions secret
   `GARMIN_DEVELOPER_KEY` of `crossly-dev/crossly-garmin`. The app is tied to this key for good.
3. Push tag `v1.0.0`. The `Release` workflow builds the signed `crossly-garmin-1.0.0.iq` and attaches it to a
   GitHub release.
4. Upload the `.iq`, fill in the fields below, add the review note with a read-only demo token, submit.

Steps 2 to 4 take a few minutes once step 1 is done.

## Form fields

| Field | Value |
| --- | --- |
| Title | `Crossly` |
| Description | The description in the app repository's STORE.md |
| What's new | `First release: Today, orders to ship, order details and a glance.` |
| Category | The closest business or productivity category the form offers |
| Price | Free, no payments |
| Languages | English |
| Privacy policy URL | https://crossly.net/privacy |
| Support | https://crossly.net/docs and support@crossly.net |
| Source code URL | https://github.com/crossly-dev/crossly-garmin |
| Permissions shown | Communications (web requests through the phone), Background (refreshes the glance about every 30 minutes) |

Review note:

```
This app needs a Crossly seller account. For review, open the app settings in the Connect IQ app and paste the
read-only demo token given below. The watch then shows revenue, orders to ship and unread messages of a demo store.
The app only reads data.
```

The demo token must be a read-only Personal Access Token of a demo store, with the scopes `analytics:read`,
`orders:read`, `inbox:read` and `listings:read`. It is created by the owner at submission time and deleted after
approval. It is never written in this repository.

## Assets

| Asset | Requirement | File |
| --- | --- | --- |
| Store icon | 500 x 500 PNG | `assets/icon-500.png` |
| Hero image | 1440 x 720 | `assets/hero-1440x720.png` |
| Screenshots | At least one, PNG | `assets/screenshot-*.png` (8 files: Today, Orders, Order detail and the glance on Venu 3, fenix 7 and Venu Sq 2) |

The screenshots are real output of Garmin's simulator running the app's demo build (sample data, no customer
data), taken and cut out by the repository's CI: run
[52889141099](https://github.com/crossly-dev/crossly-garmin/actions/runs/52889141099) of commit `b33e9eb`, folder
`screens/store` of the artifact. The demo orders carry plain item names (no other company's product names); the
marketplace of each order is still named, because that is what the app shows. The hero image is made from two
Today screens of an earlier run (numbers only).

Review: Garmin says usually within 72 hours.

The app has run in Garmin's simulator only, never on a watch.

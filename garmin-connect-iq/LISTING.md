# Garmin Connect IQ Store

**Status: not submitted. No Garmin developer account yet.** Garmin's sign-in page shows a bot check to automated
browsers, so a person has to sign in once. The listing, icon, hero image and screenshots are ready.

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
data), taken by the repository's CI. The hero image is made from two of them.

Review: Garmin says usually within 72 hours.

The app has run in Garmin's simulator only, never on a watch.

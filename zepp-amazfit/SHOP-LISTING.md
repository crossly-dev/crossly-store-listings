# Zepp App Store (Amazfit): Crossly Shop

The buyer watch app. The seller watch app, Crossly, is in [LISTING.md](LISTING.md); the two are separate store
entries with separate appIds.

**Status: not submitted. No Zepp developer account yet, and the route the app reads is not live yet.** The Zepp
sign-up form has a picture code that a person has to type. `GET https://crossly.net/api/v1/buyer/glance` answered
404 on 2026-12-30: until it is deployed the app can only show "Crossly couldn't load this right now", so it must
not be submitted before then.

App source: <https://github.com/crossly-dev/crossly-shop-zepp>. Its
[STORE.md](https://github.com/crossly-dev/crossly-shop-zepp/blob/main/STORE.md) has the listing copy, the privacy
statement to paste, the review note and the form, field by field.

Console: <https://console.zepp.com/>.

## What is left, in order

1. **Crossly:** deploy the buyer glance route, then check it with one call and a read-only buyer token (the
   command is in the app repository's TESTING.md, "one call by hand").
2. **Owner:** register at <https://console.zepp.com/> (Login, then Sign Up), once for both watch apps. Pick the
   country with care: Zepp says it cannot be changed later. Set the nickname to `Crossly`. Registering accepts the
   Zepp Developer Service Agreement linked at the bottom of the console. Free.
3. Create the app `Crossly Shop` in the console. The console gives it an appId.
4. Put that appId in `app.json` of `crossly-dev/crossly-shop-zepp` (it replaces the placeholder `1099878`; the
   same number is pinned in `test/project.test.js`), tag a release and take the `.zab` from the GitHub release.
5. Run the app on one round and one square watch (TESTING.md, step 4) and make the screenshots (see below).
6. Fill in the form from STORE.md, upload the `.zab`, add the review note with a read-only demo token, submit.

## Form fields

| Field | Value |
| --- | --- |
| App name | `Crossly Shop` |
| Short description | `Your orders on the way, offers waiting on you and price drops, on your wrist.` |
| Long description | The description in the app repository's STORE.md |
| What's new | `First release.` |
| Category | Shopping if the form offers it, else Tools or Lifestyle |
| Price | Free, no payments. Nothing can be bought from the watch. |
| Languages | English |
| Privacy statement | The text in the app repository's STORE.md. Policy URL: https://crossly.net/privacy |
| Support | support@crossly.net and https://crossly.net/shop |
| Permissions shown | Device information, Local storage |

The demo token for the review note must be a read-only Personal Access Token of a demo buyer account, with the
scopes `buyer:orders:read`, `buyer:offers:read`, `buyer:wishlist:read` and `buyer:profile:read`. It is created by
the owner at submission time and deleted after approval. It is never written in this repository.

## Assets

| Asset | Requirement | State |
| --- | --- | --- |
| Store icon | 240 x 240 PNG, a circle on a transparent background | Ready: `assets/shop-icon-240.png` |
| Screenshots, round | 360 x 360 PNG, 3 or more | **Missing** |
| Screenshots, square | 360 x 360 PNG, 3 or more | **Missing** |
| Package | `.zab` | Built by CI (artifact `crossly-shop-zepp-zab`). Needs the real appId. |

The icon is the Crossly Shop app icon (the white and green strokes on a near black square), placed whole on a
white circle by the repository's icon script, because Zepp does not accept a near black background plate. It is
the same file as `store/icon-240.png` in the app repository.

The screenshots are missing because the app has never run on a watch or in Zepp's simulator, and the simulator
needs a Zepp login. Nothing here is drawn by hand to stand in for them. Once the account exists and the route is
live they can be taken with the simulator's screenshot button.

Review: Zepp says 1 to 5 working days.

The app has passed its unit tests and a real `zeus build` in CI only. It has never run on a watch, and no request
to Crossly has succeeded yet.

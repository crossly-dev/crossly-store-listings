# Huawei AppGallery (watch app): Crossly Shop

**Status: not submitted. No Huawei developer account yet, and the app cannot load data yet.** The buyer watch app
reads one Crossly route, `GET /v1/buyer/glance`, which is not deployed. Nothing can be submitted before it is.

This is the buyer's watch app. The seller's is in [LISTING.md](LISTING.md): a separate app record with its own
bundle name.

App source: <https://github.com/crossly-dev/crossly-shop-huawei>. Its
[STORE.md](https://github.com/crossly-dev/crossly-shop-huawei/blob/main/STORE.md) has the listing copy, the links
and the full checklist.

Console: <https://developer.huawei.com/consumer/en/console>.

## What is left, in order

1. **Crossly:** deploy `GET /v1/buyer/glance`. Check: `https://crossly.net/api/v1/buyer/glance` answers 401
   without a token (today it answers 404).
2. **Owner:** the same Huawei enterprise developer account as for the phone apps
   ([huawei-appgallery](../huawei-appgallery/LISTING.md)): HUAWEI ID, then company verification with a D-U-N-S
   number or a business licence.
3. Create the app in AppGallery Connect: platform HarmonyOS, device type Sports watch, name `Crossly Shop`, bundle
   name `net.crossly.shop.watch`.
4. Make the signing key, certificate and profile in AppGallery Connect and build the signed `.app` package.
5. Run the test plan of the repository's TESTING.md on one round and one rectangular watch.
6. Make 4 to 8 screenshots (840 x 840) on a watch.
7. Fill in the listing from STORE.md and submit, with a test login and a read-only demo token in the review notes.

## Form fields

| Field | Value |
| --- | --- |
| App name | `Crossly Shop` |
| Brief introduction | `Your orders, offers and price drops from Crossly Shop on your wrist.` |
| Full introduction | The text in the app repository's STORE.md, Part 3 |
| New features | `First release: Today, Orders, Offers and Price drops for Crossly Shop buyers.` |
| Category | Shopping (or Lifestyle or Tools if the watch tab does not offer it) |
| Price | Free |
| Languages | English |
| Privacy policy URL | https://crossly.net/privacy |
| Data subject rights URL | https://privacy.crossly.net/ |
| Website | https://crossly.net/shop |
| Support | support@crossly.net |
| Release regions | Not mainland China, not European countries (see Limits) |

The demo token for the review must be a read-only Personal Access Token of a test buyer account with the scopes
`buyer:orders:read`, `buyer:offers:read`, `buyer:wishlist:read` and `buyer:profile:read`. It is created by the
owner at submission time and deleted after approval. It is never written in this repository.

## Assets

| Asset | Requirement | State |
| --- | --- | --- |
| App icon | 216 x 216 PNG | Ready: `assets/shop-icon-216.png` (the Crossly Shop mark, made by the app repository's `scripts/make-icons.mjs`) |
| Screenshots | 4 to 8, 840 x 840 | **Missing**: the app has never run in the previewer or on a watch. Nothing is drawn by hand to stand in for them |
| Package | Signed `.app` | **Missing**: CI builds an unsigned package only (artifact `crossly-shop-huawei-unsigned`) |

## Limits to know

- Huawei blocks network requests from sports watch apps in Europe, and this app depends on them. Leave European
  countries and mainland China out of the release regions.
- With a WATCH GT 5 or older paired with an iPhone the same block applies.
- Huawei may require an invitation before an account can release HarmonyOS watch apps. This is only known once
  the account exists.
- The watch app is typed into: connecting means typing 40 characters of a token on the watch.

Review: Huawei says 3 to 5 working days.

The app has never run on a watch, and has never read a real answer from Crossly.

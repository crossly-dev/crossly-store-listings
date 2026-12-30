# Huawei AppGallery (watch app)

**Status: not submitted. No Huawei developer account yet.** Furthest from ready of the three watch stores.

App source: <https://github.com/crossly-dev/crossly-huawei>. Its
[STORE.md](https://github.com/crossly-dev/crossly-huawei/blob/main/STORE.md) has the listing copy, the links and
the full checklist.

Console: <https://developer.huawei.com/consumer/en/console>.

## What is left, in order

1. **Owner:** the same Huawei enterprise developer account as for the phone apps
   ([huawei-appgallery](../huawei-appgallery/LISTING.md)): HUAWEI ID, then company verification with a D-U-N-S
   number or a business licence.
2. Create the app in AppGallery Connect: platform HarmonyOS, device type Sports watch, bundle name
   `net.crossly.watch`.
3. Make the signing key, certificate and profile in AppGallery Connect and build the signed `.app` package.
4. Make 4 to 8 screenshots (840 x 840) in Huawei's previewer or on a watch.
5. Fill in the listing from STORE.md and submit, with a test login and a read-only demo token in the review notes.

## Assets

| Asset | Requirement | State |
| --- | --- | --- |
| App icon | 216 x 216 PNG | Ready: `assets/icon-216.png` |
| Screenshots | 4 to 8, 840 x 840 | **Missing**: the app has never run in the previewer or on a watch |
| Package | Signed `.app` | **Missing**: CI builds an unsigned package only |

## Limits to know

- Huawei blocks network requests from sports watch apps in Europe, and this app depends on them. Leave European
  countries and mainland China out of the release regions.
- Huawei may require an invitation before an account can release HarmonyOS watch apps. This is only known once
  the account exists.

Review: Huawei says 3 to 5 working days.

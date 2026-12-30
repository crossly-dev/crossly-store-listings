# APKPure

**Status: not submitted. No account yet.** The developer console shows a bot check to automated browsers, so a
person has to open it.

Console: <https://developer.apkpure.com/>. Public listing: `https://apkpure.com/<name>/net.crossly.app` and
`https://apkpure.com/<name>/net.crossly.shop`.

## Account (owner)

1. Open <https://developer.apkpure.com/>, pass the check and register.
2. Claim each app. APKPure checks ownership with the contact email of the Google Play listing
   (support@crossly.net), or with other proof such as another store's record. The claim works best once the apps
   are public on Google Play.

## Form fields

| Field | Crossly Seller | Crossly Shop |
| --- | --- | --- |
| Title | `Crossly Seller` | `Crossly Shop` |
| Short description | `List once, sell on every marketplace, and keep your stock in sync.` | `Shop secondhand from independent resellers: search, offer, check out.` |
| Full description | [seller-copy](../common/seller-copy.md) | [shop-copy](../common/shop-copy.md) |
| Category | Business | Shopping |
| Privacy policy URL | https://crossly.net/privacy | https://crossly.net/privacy |

## Assets

| Asset | Requirement | File |
| --- | --- | --- |
| Icon | 512 x 512 PNG, 32-bit | `../common/assets/<app>/icon-512.png` |
| Feature graphic | 1024 x 500 | `../common/assets/<app>/feature-graphic-1024x500.png` |
| Screenshots | At least 2, 320 to 3,840 px, no taller than 2:1 | `../common/assets/<app>/phone-1..4-1200x2400.png` |
| Binary | APK | See [BINARIES.md](../BINARIES.md). APKPure compares the package name and the signature with what it already knows. |

The requirements above are the ones the console itself shows. APKPure publishes no separate documentation.

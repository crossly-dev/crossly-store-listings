# Huawei AppGallery (phone apps)

**Status: not submitted. No Huawei developer account yet.** One account covers the phone apps here and the watch
app in [huawei-appgallery-watch](../huawei-appgallery-watch/LISTING.md).

Console: <https://developer.huawei.com/consumer/en/console>. Public listing after approval:
`https://appgallery.huawei.com/app/C<appId>`.

## Account (owner)

1. Register a HUAWEI ID at <https://developer.huawei.com/consumer/en/> (asks for a date of birth and a code sent
   by text message).
2. Choose the enterprise account type and verify the company with an active D-U-N-S number or a business licence.
   Some countries also ask for the contact person's ID and a bank document. Huawei says 1 to 2 working days.
3. Accept the developer service agreement shown at registration. Cost: free.

## Form fields

| Field | Limit | Crossly Seller | Crossly Shop |
| --- | --- | --- | --- |
| App name | | `Crossly Seller` | `Crossly Shop` |
| Brief introduction | 80 characters | `List once, sell on every marketplace, and keep your stock in sync.` | `Shop secondhand from independent resellers: search, offer, check out.` |
| Full introduction | 8,000 characters | [seller-copy](../common/seller-copy.md) | [shop-copy](../common/shop-copy.md) |
| New features | 500 characters | `First release.` | `First release.` |
| Category | | Business | Shopping |
| Age rating | Huawei's own questions | 12+ | 12+ |
| Privacy policy URL | Required | https://crossly.net/privacy | https://crossly.net/privacy |
| Release countries | | All except mainland China | All except mainland China |
| Price | | Free | Free |
| Test account for review | | Seller demo login | Buyer demo login |

## Assets

| Asset | Requirement | File |
| --- | --- | --- |
| Icon | 216 x 216 PNG, 2 MB or less | `assets/<app>/icon-216.png` |
| Screenshots | 3 to 5, portrait, 2 MB or less each | `assets/<app>/screenshot-1..4-1080x1920.png` |
| Binary | APK, 64-bit | See [BINARIES.md](../BINARIES.md) |

## Things to expect

- The apps use Google's push service, which Huawei phones without Google services do not have. The apps run, but
  without push. Proper support needs Huawei's push service added to the apps. Until then this listing is of little
  use to people with recent Huawei phones, so it is the lowest priority of the phone stores.
- Mainland China needs extra company paperwork. Leave it out.

Sources: [company verification](https://developer.huawei.com/consumer/en/doc/start/atpopb-0000001062836624),
[APK release](https://developer.huawei.com/consumer/en/doc/app/agc-help-releaseapkrpk-0000001106463276),
[asset limits](https://developer.huawei.com/consumer/en/doc/agcapi-file-requirement).

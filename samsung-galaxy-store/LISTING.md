# Samsung Galaxy Store

**Status: not submitted. No seller account yet.** Everything else is ready.

Console: <https://seller.samsungapps.com/>. Public listing after approval:
`https://galaxystore.samsung.com/detail/net.crossly.app` and `https://galaxystore.samsung.com/detail/net.crossly.shop`.

## Account (owner)

1. Sign up at <https://seller.samsungapps.com/join/signUpWithSamsungAccount.as> with a Samsung account. A Samsung
   account asks for a person's name and date of birth and for two-step verification by phone.
2. Accept the Seller Portal terms and conditions.
3. Ask for commercial seller status as a company. The Seller Portal guide says Android apps need it, and that
   sellers outside China prove the company with a D-U-N-S number. Samsung says the check takes about 4 working days,
   and up to 10 more for the D-U-N-S check. Cost: free.

## Form fields

| Field | Limit | Crossly Seller | Crossly Shop |
| --- | --- | --- | --- |
| App title | 100 bytes | `Crossly Seller` | `Crossly Shop` |
| Short description | 40 bytes | `List once, sell on every marketplace` | `Shop secondhand from real resellers` |
| Description | 4,000 bytes | Full description in [seller-copy](../common/seller-copy.md) | Full description in [shop-copy](../common/shop-copy.md) |
| Tags | 5 | crosslisting, reseller, inventory, ecommerce, selling | secondhand, thrift, vintage, shopping, resale |
| Category | | Office (or Tool) | Shopping |
| Age rating | Samsung's own steps | 12+ | 12+ |
| Paid or free | | Free | Free |
| In-app purchase | | No | No |
| Uses Google services | | Yes | Yes |
| Countries | | All except mainland China | All except mainland China |
| Privacy policy URL | | https://crossly.net/privacy | https://crossly.net/privacy |
| Support email | | support@crossly.net | support@crossly.net |
| Website | | https://crossly.net | https://crossly.net/shop |
| Test account | Required | Seller demo login | Buyer demo login |

Samsung checks listing words against a list of other companies' names. The copy names no marketplace on purpose:
keep it that way.

## Assets

| Asset | Requirement | File |
| --- | --- | --- |
| Icon | 512 x 512 PNG, 1,024 KB or less | `../common/assets/<app>/icon-512.png` |
| Screenshots | 4 to 8, 320 to 3,840 px, no taller than 2:1 | `../common/assets/<app>/phone-1..4-1200x2400.png` |
| Hero image | Games only | Not needed |
| Binary | APK | See [BINARIES.md](../BINARIES.md) |

Data answers: [content rating and privacy](../common/content-rating-and-privacy.md).

## Review

Two steps: a first check, then a test on a device. Samsung gives no fixed time. A test login is mandatory.

Sources: [Seller Portal guide](https://seller.samsungapps.com/getSellerGuide.as),
[Galaxy Store FAQ](https://developer.samsung.com/galaxy-store/faq.html),
[Content Publish API](https://developer.samsung.com/galaxy-store/galaxy-store-developer-api/content-publish-api/reference.html).

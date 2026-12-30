# Amazon Appstore

**Status: not submitted. An Amazon account exists for integrations@crossly.net (email confirmed), stopped at
Amazon's mandatory mobile number step. The developer registration has not been started.**

Since August 2025 the Amazon Appstore serves Fire tablets and Fire TV only, not Android phones. The listing is a
normal amazon.com product page, which is the main reason to be there.

Console: <https://developer.amazon.com/apps-and-games/console/apps/list.html>.

## Account (owner)

1. Sign in at <https://developer.amazon.com/settings/console/registration> with the saved login and add a mobile
   number when asked (Amazon sends a text message).
2. Fill in the developer profile as the company (Crossly, https://crossly.net, support@crossly.net).
3. Accept the Amazon Developer Services Agreement, which includes the app distribution terms:
   <https://developer.amazon.com/support/legal/da>.
4. Complete Amazon's identity check if the console asks for one. Cost: free.

## Form fields

| Field | Limit | Crossly Seller | Crossly Shop |
| --- | --- | --- | --- |
| App title | | `Crossly Seller` | `Crossly Shop` |
| Category | | Business | Shopping |
| Short description | about 1,200 characters | The first paragraph of the full description | The first paragraph of the full description |
| Long description | 4,000 characters | [seller-copy](../common/seller-copy.md) | [shop-copy](../common/shop-copy.md) |
| Product feature bullets | 3 to 5 | Feature bullets in seller-copy | Feature bullets in shop-copy |
| Keywords | | Keywords in seller-copy | Keywords in shop-copy |
| Price | | Free | Free |
| In-app purchasing | | No | No |
| Contains ads | | See the rating page | Yes |
| Privacy policy URL | | https://crossly.net/privacy | https://crossly.net/privacy |
| Customer support email and website | | support@crossly.net, https://crossly.net | support@crossly.net, https://crossly.net/shop |
| Device support | | Fire tablets. Not Fire TV. | Fire tablets. Not Fire TV. |
| Testing instructions | | Reviewer note and seller demo login | Reviewer note and buyer demo login |

## Assets

| Asset | Requirement | File |
| --- | --- | --- |
| Small icon | 114 x 114 PNG | `assets/<app>/icon-114.png` |
| Large icon | 512 x 512 PNG | `../common/assets/<app>/icon-512.png` |
| Screenshots | 3 to 10, fixed sizes such as 1080 x 1920 | `assets/<app>/screenshot-1..4-1080x1920.png` (the phone screenshots on a 9:16 canvas) |
| Promotional image | 1024 x 500 | `../common/assets/<app>/feature-graphic-1024x500.png` |
| Binary | APK or bundle | See [BINARIES.md](../BINARIES.md) |

## Things to expect

- Push notifications do not work on Fire tablets.
- The first version must be uploaded in the console. Amazon's submission API handles updates only.

Sources: [submission guide](https://developer.amazon.com/docs/app-submission/understanding-submission.html),
[store listing fields](https://developer.amazon.com/docs/app-submission/add-store-listing-information.html),
[release notes](https://developer.amazon.com/docs/app-submission/release-notes.html).

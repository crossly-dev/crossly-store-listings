# Crossly store listings

Listing text, images and submission notes for the app stores Crossly is in or is going into, beyond the Apple App
Store and Google Play. One folder per store. Shared text and images are in [`common`](common).

Crossly is a crosslisting and inventory tool for resellers: <https://crossly.net>.

## Apps

| App | What it is | Identifier |
| --- | --- | --- |
| Crossly Seller | Android app for sellers | `net.crossly.app` |
| Crossly Shop | Android app for buyers | `net.crossly.shop` |
| Crossly for Garmin | Watch companion for sellers | [crossly-garmin](https://github.com/crossly-dev/crossly-garmin) |
| Crossly for Amazfit | Watch companion for sellers | [crossly-zepp](https://github.com/crossly-dev/crossly-zepp) |
| Crossly for Huawei watches | Watch companion for sellers | [crossly-huawei](https://github.com/crossly-dev/crossly-huawei) |
| Crossly Shop for Garmin | Watch companion for buyers | [crossly-shop-garmin](https://github.com/crossly-dev/crossly-shop-garmin) |
| Crossly Shop for Amazfit | Watch companion for buyers | [crossly-shop-zepp](https://github.com/crossly-dev/crossly-shop-zepp) |
| Crossly Shop for Huawei watches | Watch companion for buyers | [crossly-shop-huawei](https://github.com/crossly-dev/crossly-shop-huawei) |

## Status

As of 2026-12-30. Both Android apps are submitted to Uptodown and waiting for its editors. Nothing else is
submitted yet.

| Store | Apps | Listing text | Images | Binary | Account | State |
| --- | --- | --- | --- | --- | --- | --- |
| [Samsung Galaxy Store](samsung-galaxy-store/LISTING.md) | Seller, Shop | Ready | Ready | Ready (APK) | None | Waiting for the seller account |
| [Uptodown](uptodown/LISTING.md) | Seller, Shop | Ready | Ready | Ready (APK) | Yes | **Submitted 2026-12-30, in review** (console status "Pending revision") |
| [APKPure](apkpure/LISTING.md) | Seller, Shop | Ready | Ready | Ready (APK) | None | Waiting for the account |
| [Amazon Appstore](amazon-appstore/LISTING.md) | Seller, Shop | Ready | Ready | Ready (APK) | Started | Waiting for a mobile number and the developer registration |
| [Xiaomi GetApps](xiaomi-getapps/LISTING.md) | Seller, Shop | Ready | Ready | Ready (APK) | None | Low priority. Waiting for the account |
| [Huawei AppGallery](huawei-appgallery/LISTING.md) | Seller, Shop | Ready | Ready | Ready (APK) | None | Low priority. Waiting for the account |
| [Garmin Connect IQ](garmin-connect-iq/LISTING.md) | Garmin watch app | Ready | Ready | Needs the developer key | None | Waiting for the account |
| [Zepp App Store](zepp-amazfit/LISTING.md) | Amazfit watch app | Ready | Icon only | Needs the appId | None | Waiting for the account |
| [Huawei AppGallery, watch](huawei-appgallery-watch/LISTING.md) | Huawei watch app | Ready | Icon only | Needs signing | None | Waiting for the account |
| [Garmin Connect IQ, Crossly Shop](garmin-connect-iq/SHOP-LISTING.md) | Garmin buyer watch app | Ready | Ready | Needs the developer key | None | Waiting for the account and for the buyer glance route to be live |
| [Zepp App Store, Crossly Shop](zepp-amazfit/SHOP-LISTING.md) | Amazfit buyer watch app | Ready | Icon only | Needs the appId | None | Waiting for the account and for the buyer glance route to be live |
| [Huawei AppGallery, watch, Crossly Shop](huawei-appgallery-watch/SHOP-LISTING.md) | Huawei buyer watch app | Ready | Icon only | Needs signing | None | Waiting for the account and for the buyer glance route to be live |

Stores that were looked at and left out: [REJECTED.md](REJECTED.md).

## What is in each folder

- `LISTING.md`: how to get an account, every form field with its value, the list of images, and what to expect in
  review.
- `assets/`: images in that store's own sizes, when they differ from the shared ones.

Shared files:

- [`common/seller-copy.md`](common/seller-copy.md) and [`common/shop-copy.md`](common/shop-copy.md): titles,
  short and full descriptions, feature bullets, keywords.
- [`common/content-rating-and-privacy.md`](common/content-rating-and-privacy.md): data, ads, purchases and age
  rating answers.
- [`common/assets`](common/assets): icon (512 x 512), feature graphic (1024 x 500) and four phone screenshots
  (1200 x 2400) per app.
- [`BINARIES.md`](BINARIES.md): which file each store takes and how it is made.

## Where the images come from

The phone screenshots are captures of the real apps with demo accounts. Four per app: for the seller app the four
that are on Google Play, for the buyer app the two that are on Google Play plus the welcome screen and the account
screen. The watch screenshots are output of Garmin's simulator. No screen was drawn by hand.

## Rules for the text

Plain words. No claim the Android apps do not meet. Phone listings name no marketplace, because several stores
reject other companies' names in listing text.

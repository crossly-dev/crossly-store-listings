# Content rating, data and privacy answers

The data table matches what was declared on Google Play for the same builds (Play data safety export,
2026-12-26). Use it on every store so the listings agree with each other. The rating answers further down are a
proposal written from what the apps do: the person who submits should check them against the answers saved in the
Play Console before using them.

## Data collected

Both apps collect data, do not sell it, send all of it encrypted, and let the user ask for deletion at
https://privacy.crossly.net/. Accounts are created with email and password or with a sign-in provider.

| Data | Seller | Shop | Why | Required or optional |
| --- | --- | --- | --- | --- |
| Name, email, user ID | Yes | Yes | App functions, account | Required |
| Address | Yes | Yes | App functions (shipping) | Optional |
| Phone number | Yes | Yes | App functions, account | Optional |
| Payment card or bank details | No | Yes | Checkout, fraud prevention (handled by the payment processor) | Optional |
| Purchase history | No | Yes | App functions, personalisation, account | Required |
| Other financial information (sales, fees, payouts) | Yes | No | App functions | Required |
| Approximate location | Yes | Yes | App functions, fraud prevention | Required |
| Precise location | No | No | | |
| Messages inside the app | Yes | Yes | App functions | Required |
| Photos and videos | Yes | Yes | App functions (listing photos, attachments) | Optional |
| Crash logs and diagnostics | Yes | Yes | Analytics | Required |
| App interactions, in-app search history | Yes | Yes | App functions, analytics | Required |
| Content the user creates (listings, reviews, messages) | Yes | Yes | App functions | Required |
| Device ID | Yes | Yes | App functions, fraud prevention | Required |
| Contacts, health, calendar, SMS, call logs, files, audio, browsing history | No | No | | |

"Shared with third parties": No on Play (data goes only to service providers working for Crossly).

## Advertising

| | Seller | Shop |
| --- | --- | --- |
| Contains ads | No (check the Play Console answer) | Yes (sponsored listings from sellers) |

## Purchases

| | Seller | Shop |
| --- | --- | --- |
| In-app purchases through the store's billing | No | No |
| Sells digital goods in the Android app | No | No |
| Sells physical goods | No | Yes, by card |

## Financial features

Seller: none declared. Funding, staking, tokens and similar screens are not in the Android app: they open the
website instead. Shop: points and rewards only. Do not tick lending, crypto or trading on any store form.

## Age and content rating

| Question | Seller | Shop |
| --- | --- | --- |
| Target audience | Adults (18 and over) | Adults (18 and over) |
| Google Play rating | Set in the Play Console (copy it from there) | Teen |
| Violence, blood, fear | No | No |
| Sexual content or nudity | No | No |
| Profanity | No | No |
| Drugs, alcohol, tobacco | No | No |
| Gambling, simulated gambling | No | No |
| Users can talk to each other | Yes, buyer and seller messages | Yes, buyer and seller messages |
| Users can post content others see | Yes, listings | Yes, reviews and offers |
| Shares the user's location with other users | No | No |
| Lets users buy things | No | Yes, physical goods |
| Unrestricted web access | No | No |

For stores with their own age steps, the honest choice is the one that fits "shopping app with messages between
users": Samsung 12+, Huawei 12+, Xiaomi 12+, Amazon "guidance suggested" for user-generated content. The owner
can choose a stricter step.

## Permissions to explain if a store asks

Camera (listing photos, scanning), photos (choosing listing photos), microphone (video with sound, voice input),
notifications, approximate location, NFC (seller app: reading and writing tags), biometric unlock.

## Sign-in for reviewers

Every store asks for a test login because both apps need an account. Demo accounts exist for this (a seller demo
store with sample listings and orders, and a buyer account). Their passwords are not in this repository: the person
who submits pastes them into the store's "review notes" or "test account" field.

Reviewer note to paste with the login:

```
Sign in with the test account below (email and password, no code needed).
Seller app: the account already has sample listings, orders and messages. Connecting a marketplace account is
optional and is not needed to review the app.
Shop app: browsing works without an account. The test account can make offers and reach checkout.
```

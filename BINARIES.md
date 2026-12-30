# Binaries

No binary is stored in this repository. This page says which file each store takes and where it comes from.

## What exists today

Both apps are built by Expo Application Services (EAS) with the `production` profile. Each build is an Android App
Bundle (`.aab`) signed with Crossly's own upload key. Crossly holds that key (EAS manages it and a backup is kept
with the company's other signing keys). Google Play re-signs with a different key that only Google holds, so a file
downloaded from Play cannot be used elsewhere, but the EAS bundle can.

| App | Package | Version | Version code | Source |
| --- | --- | --- | --- | --- |
| Crossly Seller | `net.crossly.app` | 1.0.0 | 7 | EAS build `07f4072f-8076-42b7-aab5-64cd3b1aaa0d` |
| Crossly Shop | `net.crossly.shop` | 1.0.0 | 12 | EAS build `0f8983c9-b88e-4c96-9f24-27f575f3e104` |

These are the same builds that are in Google Play closed testing.

From each bundle a universal APK was made with Google's `bundletool`, signed with the same upload key:

| File | SHA-256 |
| --- | --- |
| `crossly-seller-1.0.0-7-universal.apk` (142 MB) | `7e82f210e8596b547348a0afddba205d56032ffac1b595e9e8ab8f35d1dd1668` |
| `crossly-shop-1.0.0-12-universal.apk` (152 MB) | `ac147ae331ffdd114f3dbedc3adad4244a71f7655170decaa58beb00d36914be` |

Signing certificate SHA-256 (public information, stores show it):

| App | Certificate SHA-256 |
| --- | --- |
| Crossly Seller | `C8:05:8F:58:35:99:22:E9:D3:B2:59:57:CD:AF:05:0C:AA:3C:C2:44:81:F3:5B:EB:C3:28:C6:A1:1F:68:A2:41` |
| Crossly Shop | `6C:6E:12:E5:04:90:5B:25:82:50:DE:2E:8D:D7:23:DB:A5:02:BA:8F:77:F1:62:AB:EA:0A:D1:61:E6:AF:12:A2` |

## Which file each store takes

| Store | Upload | Note |
| --- | --- | --- |
| Samsung Galaxy Store | The universal APK | Samsung also takes a bundle, but then it manages a key and the app can never go back to APK. Use the APK. |
| Amazon Appstore | The APK or the bundle | Amazon removes the signature and signs with its own key for the account. |
| Huawei AppGallery | The universal APK | A bundle would need Huawei's signing service. |
| Xiaomi GetApps | The universal APK | Bundles are not accepted. |
| Uptodown | The universal APK | |
| APKPure | The universal APK | |

## Making the next APK

Later versions should come straight from EAS as an APK. Add this profile to `eas.json` of the app
(`packages/mobile` for the seller app, `packages/shop` for the buyer app):

```json
"store-apk": {
  "extends": "production",
  "android": { "buildType": "apk" }
}
```

and build with:

```bash
npx eas-cli@latest build --platform android --profile store-apk --non-interactive --no-wait
```

It uses the same upload key and the same remote version code counter as the Play builds, so a store APK always has
a higher version code than the build before it.

To turn an existing bundle into an APK instead:

```bash
java -jar bundletool.jar build-apks --mode=universal \
  --bundle=app.aab --output=app.apks \
  --ks=upload.keystore --ks-key-alias=<alias> --ks-pass=file:store.pass --key-pass=file:key.pass
unzip app.apks universal.apk
```

## Things to know before the first upload

- **One phone, one source.** An app installed from one of these stores is signed with the upload key. The same app
  installed from Google Play is signed with Google's key. Android will not update one with the other: the user has
  to uninstall first. This is normal for apps that are in several stores.
- **Push notifications** use Google's service. They work on Samsung and Xiaomi phones. They do not work on Huawei
  phones without Google services, or on Amazon Fire tablets. The apps still run there, without push.
- **Links that open the app** (`https://crossly.net/...`) are verified against a list of signing certificates that
  crossly.net publishes. The two certificates above have to be on that list for store builds, or such links open
  the browser instead of the app.
- **Samsung asks** whether the app uses Google services: answer Yes. The only effect is that the app is not offered
  in mainland China.
- These builds have been run on an emulator only.

## Watch apps

| Store | File | State |
| --- | --- | --- |
| Garmin Connect IQ | `.iq`, built by the `Release` workflow of `crossly-dev/crossly-garmin` on tag `v1.0.0`, signed with the developer key in the repository secret `GARMIN_DEVELOPER_KEY` | The secret does not exist yet. The key is generated once, after the Garmin developer account exists. |
| Zepp (Amazfit) | `.zab`, built by the `Release` workflow of `crossly-dev/crossly-zepp` | Needs the real appId from the Zepp console in `app.json` first. |
| Huawei AppGallery (watch) | Signed `.app` | Needs the signing certificate and profile from AppGallery Connect. CI builds an unsigned package only. |

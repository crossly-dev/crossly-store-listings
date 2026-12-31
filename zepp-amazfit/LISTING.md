# Zepp App Store (Amazfit)

**Status on 2026-12-30: not submitted. The developer account exists (nickname Crossly, country United States),
the app is created in the console with appId `1145493`, and the package `crossly-zepp-v0.1.0.zab` carries that
appId** (<https://github.com/crossly-dev/crossly-zepp/releases/tag/v0.1.0>; the console read it and listed round
and square watches). Open:

1. **Screenshots.** The form requires 1 to 10 PNG per shape, 360 x 360 px: round (transparent background) and
   square. None exist.
2. A read-only demo token for the review note.
3. The form's "Work Statement" box (Zepp Open Platform Service Agreement, already ticked by the console) and
   **Submit for Review** are pressed by a person. The console has no "save draft": a filled form lives only in
   the browser tab. `repro/_zepp_fill_release.mjs seller` fills it again in one go.

Form values the console offers and the ones chosen: Service Category `General`; App Classification
`Productivity`; Distribution `Global`; Pricing `Free`; App Permissions `Connect to the network`; third party
SDKs `No`; full music tracks `No`. Console record: <https://console.zepp.com/#/service/app/audit/form/create/app?id=17504>.

App source: <https://github.com/crossly-dev/crossly-zepp>. Its
[STORE.md](https://github.com/crossly-dev/crossly-zepp/blob/main/STORE.md) has the listing copy, the privacy
statement to paste and the form, field by field.

Console: <https://console.zepp.com/>.

## What is left, in order

1. **Owner:** register at <https://console.zepp.com/> (Login, then Sign Up). Pick the country with care: Zepp says
   it cannot be changed later. Set the nickname to `Crossly`. Registering accepts the Zepp Developer Service
   Agreement linked at the bottom of the console. Free.
2. Create the app `Crossly` in the console. The console gives it an appId.
3. Put that appId in `app.json` of `crossly-dev/crossly-zepp` (it replaces the placeholder `1099877`), tag a
   release and take the `.zab` from the GitHub release.
4. Make the screenshots (see below), fill in the form from STORE.md, upload the `.zab`, submit.

## Assets

| Asset | Requirement | State |
| --- | --- | --- |
| Store icon | 240 x 240 PNG, a circle on a transparent background | Ready: `assets/icon-240.png` |
| Screenshots, round | 360 x 360 PNG, 3 or more | **Missing** |
| Screenshots, square | 360 x 360 PNG, 3 or more | **Missing** |
| Package | `.zab` | Built by CI. Needs the real appId. |

The screenshots are missing because the app has never run on a watch or in Zepp's simulator, and the simulator
needs a Zepp login. Nothing here is drawn by hand to stand in for them. Once the account exists they can be taken
with the simulator's screenshot button.

Review: Zepp says 1 to 5 working days.

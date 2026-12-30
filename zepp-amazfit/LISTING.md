# Zepp App Store (Amazfit)

**Status: not submitted. No Zepp developer account yet.** The Zepp sign-up form has a picture code that a person
has to type.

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

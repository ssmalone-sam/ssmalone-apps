# ssmalone-apps

Privacy policies, support pages and other public information for apps, published with GitHub Pages at
<https://ssmalone-sam.github.io/ssmalone-apps/>.

## Layout

```
index.md            List of apps
netcheck/
  index.md          NetCheck overview
  privacy.md        Privacy policy  → /ssmalone-apps/netcheck/privacy.html
  support.md        Support         → /ssmalone-apps/netcheck/support.html
```

GitHub Pages builds the Markdown into HTML with Jekyll, so `privacy.md` is served as `privacy.html`.

## Adding an app

1. Make a folder named after the app, with `index.md`, `privacy.md` and `support.md`. Copy NetCheck's as a start.
2. Rewrite the privacy policy for what that app actually does with data. Each app needs its own.
3. Add the app to `index.md`.
4. Give App Store Connect the full URLs of the privacy and support pages.

## Updating a privacy policy

Change the "Last updated" date at the top, and keep it in step with the app's privacy details in App Store
Connect and its privacy manifest (`PrivacyInfo.xcprivacy`).

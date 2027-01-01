# ssmalone-apps

Privacy policies, support pages and other public information for apps, published with GitHub Pages at
<https://ssmalone-sam.github.io/ssmalone-apps/>.

## Layout

```
index.md            List of apps
tumblecast/
  index.md          TumbleCast overview
  privacy.md        Privacy policy  → /ssmalone-apps/tumblecast/privacy.html
  support.md        Support         → /ssmalone-apps/tumblecast/support.html
dayspan/, netecho/  Redirects only (see below)
```

GitHub Pages builds the Markdown into HTML with Jekyll, so `privacy.md` is served as `privacy.html`.

## Dayspan and NetEcho moved to ssmalone.net

On 2027-01-01 Dayspan's and NetEcho's pages (product page, user guide, privacy policy and support) moved to the
[ss-website](https://github.com/ssmalone-sam/ss-website) repo, served by Vercel at <https://ssmalone.net/dayspan/> and
<https://ssmalone.net/netecho/>, with the same file names. Edit them there.

Each of their pages here is now a stub with `redirect_to:` in its front matter, so the old addresses, which older app
builds and App Store Connect may still use, send visitors to the same page on ssmalone.net. NetEcho's `/netcheck/`
addresses still redirect too, through `redirect_from`. Keep the stubs for as long as anything might link to them.

## Adding an app

1. Make a folder named after the app, with `index.md`, `privacy.md` and `support.md`. Copy TumbleCast's pages as a
   start, or NetEcho's privacy and support pages in the ss-website repo.
2. Rewrite the privacy policy for what that app actually does with data. Each app needs its own.
3. Add the app to `index.md`.
4. Give App Store Connect the full URLs of the privacy and support pages.

## Updating a privacy policy

Change the "Last updated" date at the top, and keep it in step with the app's privacy details in App Store
Connect and its privacy manifest (`PrivacyInfo.xcprivacy`).

## Renaming an app

Move its folder with `git mv`, and add `redirect_from` to each page's front matter with the old address, as
NetEcho's pages do for `/netcheck/`. The `jekyll-redirect-from` plugin, which GitHub Pages supports, makes the
old addresses redirect.

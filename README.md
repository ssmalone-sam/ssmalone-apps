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
dayspan/
  index.md          Dayspan Weather's start page: what it is, its tabs and links
  site.css          Styles shared by all of Dayspan's pages (NetEcho's, in the app's colours)
  images/icon.png   The app icon, for the menu and the browser tab
  privacy.md        Privacy policy  → /ssmalone-apps/dayspan/privacy.html
  support.md        Support         → /ssmalone-apps/dayspan/support.html
  guide/            User guide      → /ssmalone-apps/dayspan/guide/
    index.md        Getting started: places, refreshing, the alerts banner, location permission
    <page>.md       One page per tab (today, daylight, map, alerts) and for places and more
netecho/
  index.html        NetEcho's product page (formerly NetCheck): HTML, using site.css and some styles of its own
  site.css          Styles shared by all of NetEcho's pages
  images/           The product page's icon, screenshots and font (Figtree, with its license)
  privacy.md        Privacy policy  → /ssmalone-apps/netecho/privacy.html
  support.md        Support         → /ssmalone-apps/netecho/support.html
  guide/            User guide      → /ssmalone-apps/netecho/guide/
    index.md        Getting started: Home, running a tool, sharing, History, Settings
    <tool>.md       One page per tool (ping, multi-ping, traceroute, dns, whois, port-scan,
                    network-scan, speed-test, cidr). The app links to these names, so keep them
    images/         Screenshots, scaled down from the App Store set
```

GitHub Pages builds the Markdown into HTML with Jekyll, so `privacy.md` is served as `privacy.html`.

NetEcho's guide, privacy and support pages use `_layouts/netecho.html`, set with `layout: netecho` at the top of each.
Its list of tools is in `_data/netecho_tools.yml`: add a tool there and it appears on the product page, on the guide's
start page and in the guide's menu. Dayspan's pages work the same way, with `_layouts/dayspan.html` (`layout: dayspan`), its pages listed in
`_data/dayspan_tabs.yml` and drawn by `_includes/dayspan-tabs.html`. Other apps' pages use the site's theme.

## Adding an app

1. Make a folder named after the app, with `index.md`, `privacy.md` and `support.md`. Copy NetEcho's
   privacy and support pages as a start.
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

# seoulmal.com

**Folded for good 2026-12-24 (RDM-cp-sm-kf-fold-for-good; folded on 2026-12-12 and back for ten days before that).**
SeoulMal and its in-app purchases were removed from sale in every storefront. The site keeps only what installed
copies link to: `/privacy/` and `/support/` (with `css/`, `icon-app.png`, the favicons, and `js/i18n.js` + `js/strings.js`,
which write the help page in 19 languages). `/` and `404.html` are a noindex page that sends people to swiftian.com.
The language pages, `js/track.js`, `tools/`, `og.png` and the App Store button were removed; git history has them.
SeoulMal left the Swiftian bar on every site (swiftian.com `tools/app_menu.py`).
The server goes off on 2027-01-24: that day the help page's "we answer inside the app" goes too, the e-mail address stays.

## Before the fold

Static site on GitHub Pages (ThinkSwift/seoulmal.com, branch `main`, root). No build step. DNS on Cloudflare, DNS only —
never proxied in front of Pages.

- Looks like the app: paper, ink, teal and the dancheong accents of SeoulMal `Theme.swift`. One look, no dark set.
- Copy lives in `js/strings.js` (en + 18, the apps' 19 UI locales). Change it through a patch:
  `python3 tools/strings.py patch js/strings.js <patch.json>` (it checks placeholders).
- Language pages `/<lang>/` are generated: after editing `index.html`, `js/strings.js` or the app's store listing
  (`~/Projects/SeoulMal/fastlane/metadata`), run `python3 tools/locale-pages.py`. Each page names its language in
  `<html data-lang>`; `js/i18n.js` reads that first. `<title>` and description come from the store listing.
- `privacy/` is the app's privacy policy (English, like the other apps) and the App Store privacy URL.
  `support/` is the App Store support URL.
- Events go to the shared web events endpoint as `seoulmal.com` (`js/track.js`, App Store taps).
- The App Store button (home and every language page) links to id6827867733 with `?ct=web-sm-home`, plus the
  `apple-itunes-app` meta; it went in on 2026-11-11, the day after iOS 1.0 went live (Mac 1.0 was still in review).

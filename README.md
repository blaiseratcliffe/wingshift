# WingShift Offline

WingShift Offline is an iPhone app for compatible Avinox-powered e-bikes. Riders pair their bike with Avinox Ride before traveling, then use WingShift to adjust region settings over Bluetooth without an internet connection.

This repository contains the public website at [wingshift.app](https://wingshift.app/), hosted on GitHub Pages. The `CNAME` file sets that domain.

[Overview](https://wingshift.app/) · [Travel guide](https://wingshift.app/support/#travel) · [Support](https://wingshift.app/support/) · [Privacy policy](https://wingshift.app/privacy/)

## Preview locally

The site uses plain HTML and CSS, with one short script on the overview page, and no build step. From the repository root, run the following command with Python 3.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open [localhost](http://127.0.0.1:8000/) and follow the Support and Privacy links to check navigation and styling. Press Ctrl+C to stop the server.

## Edit the site

| File | Contents |
| --- | --- |
| [index.html](index.html) | App overview: changing the region and what each region’s limit is |
| [support/index.html](support/index.html) | Compatibility, pairing, troubleshooting, and FAQs |
| [privacy/index.html](privacy/index.html) | App privacy policy and GitHub Pages hosting disclosure |
| [site.css](site.css) | Shared styles for all three pages |
| [fonts/](fonts) | The headline font, Barlow Condensed Bold, and its licence (SIL Open Font License 1.1) |
| [shots/](shots) | App screenshots shown on the overview page. The `en-store-` ones are from the iPhone simulator; the `demo-` ones (a change from 25 to 45 km/h) are from the app’s demo page |
| [share.jpg](share.jpg) | The picture shown when a link to the site is shared (1200 × 630) |
| [sitemap.xml](sitemap.xml), [robots.txt](robots.txt) | The list of pages for search engines, and the file that points crawlers to it |
| [google8ee5260ad9c50ac3.html](google8ee5260ad9c50ac3.html) | Proves to Google Search Console who owns the site. Removing it ends the verification |
| [BingSiteAuth.xml](BingSiteAuth.xml) | The same proof for Bing Webmaster Tools. Removing it ends the verification |

Keep support instructions and privacy disclosures in sync with the app’s Help content. Use relative links so pages and assets load both at wingshift.app and in the local preview. The exceptions are the addresses in each page’s `<head>` that search engines and link previews read (the canonical address, the `og:` tags and the data block): those must be full `https://wingshift.app/` addresses. The data block on the Support page repeats its frequently asked questions word for word, so change both together.

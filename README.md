# WingShift Offline

WingShift Offline is an iPhone app for compatible Avinox-powered e-bikes. Riders pair their bike with Avinox Ride before traveling, then use WingShift to adjust region settings over Bluetooth without an internet connection.

This repository contains the public website hosted on GitHub Pages.

[Overview](https://blaiseratcliffe.github.io/wingshift/) · [Travel guide](https://blaiseratcliffe.github.io/wingshift/support/#travel) · [Support](https://blaiseratcliffe.github.io/wingshift/support/) · [Privacy policy](https://blaiseratcliffe.github.io/wingshift/privacy/)

## Preview locally

The site uses plain HTML and CSS with no build step. From the repository root, run the following command with Python 3.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open [localhost](http://127.0.0.1:8000/) and follow the Support and Privacy links to check navigation and styling. Press Ctrl+C to stop the server.

## Edit the site

| File | Contents |
| --- | --- |
| [index.html](index.html) | App overview and travel guidance |
| [support/index.html](support/index.html) | Compatibility, pairing, troubleshooting, and FAQs |
| [privacy/index.html](privacy/index.html) | App privacy policy and GitHub Pages hosting disclosure |
| [site.css](site.css) | Shared styles for all three pages |

Keep support instructions and privacy disclosures in sync with the app’s Help content. Use relative links so pages and assets load under the `/wingshift/` path on GitHub Pages.

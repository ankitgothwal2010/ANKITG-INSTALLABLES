# AnkitG Family Tools

**Official 4-Platform Download Portal** for AnkitG Family Tools.

Developed by **Ankit Gothwal**  
Copyright © 2026 Ankit Gothwal. All rights reserved.

## Overview

AnkitG Family Tools is presented as a family-focused toolkit with a portal for platform downloads and a searchable catalogue of 100 tools. The portal is built with HTML, CSS, and JavaScript, with Tailwind CSS loaded from its CDN.

## Features

- Download portal for four platform types: Android (`.apk`), iOS (`.ipa`), Linux (`.deb`), and Windows (`.exe`).
- Searchable catalogue of 100 listed tools.
- English and Hindi tool labels.
- Categories covering PDF, images, video/audio, QR and security, and family utilities.
- Installation-guide interface.
- SHA-256 display/copy interface where values are provided.
- Licensing information displayed on the portal.

> **Important:** A platform card does not mean that a build is currently available. Add and verify each real release file and its download URL before announcing that platform as downloadable. Verify the actual app's offline behaviour and privacy claims independently.

## Licensing information shown on the portal

The current HTML lists 100 free uses and these activation options:

| Plan | Price shown |
|---|---:|
| 6 months | ₹15 |
| 1 year | ₹25 |
| 2 years | ₹50 |
| 3 years | ₹60 |
| 5 years | ₹90 |
| Lifetime | ₹149 |

The portal displays the UPI ID `9784209174@fam`. Confirm payment details and licensing implementation before publishing.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. To publish the portal, upload `index.html` and any required assets to the repository.

No build step is required for the current single-file HTML portal. The page currently loads Tailwind CSS from a CDN, so an internet connection is needed for that stylesheet unless you bundle CSS locally.

## Publish with GitHub Pages

1. Push the website files to your GitHub repository.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select your publishing branch (often `main`) and folder (`/root`), then save.
5. Wait for GitHub Pages to publish the site and open the URL shown in Pages settings.

### Custom domain

In **Settings → Pages → Custom domain**, enter a domain you own, such as `tools.example.com` (without `https://` or a path), then configure the DNS records required by GitHub Pages.

## Before publishing

- Add valid release URLs and upload the actual installers.
- Confirm version numbers, file sizes, and SHA-256 hashes.
- Test every download and installation guide.
- Do not put admin passwords, API keys, or other secrets in public HTML or README files.
- A password check implemented only in client-side HTML/JavaScript is not secure server-side authentication.
- Ensure privacy, offline-use, compatibility, and payment statements accurately describe the released app.

## Credits

Created by **Ankit Gothwal**.

Copyright © 2026 Ankit Gothwal. All rights reserved.

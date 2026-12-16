# MomeGif Website

Official English (U.S.) marketing and support website for MomeGif, built as a self-contained static site for GitHub Pages.

## Pages

| Page | Path | Purpose |
|---|---|---|
| Marketing home | `index.html` | Product story, features, privacy overview, pricing posture, and App Store availability status |
| Support & FAQ | `support/index.html` | Feature overview, frequently asked questions, and support contact instructions |
| Privacy Policy | `privacy.html` | Effective December 11, 2026; applies to MomeGif 1.0 on iOS and iPadOS |

## Structure

```text
.
├── .nojekyll
├── index.html
├── marketing.css
├── privacy.html
├── styles.css
├── support/
│   └── index.html
└── assets/
    └── app-icon.png
```

The site uses relative links only, so it works at a project URL such as `https://<username>.github.io/<repository>/` and at a custom domain root. There is no build step, JavaScript, remote font, analytics script, or advertising tracker in these pages.

## Local preview

Serve this directory over HTTP:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080/`.

## GitHub Pages

Publish from the `main` branch, folder `/` (root). The included `.nojekyll` file tells GitHub Pages to serve the files as-is.

## Before App Store Connect submission

- Confirm that the deployed Support URL, Privacy Policy URL, and privacy-choices anchor are publicly reachable over HTTPS.
- Confirm that `sunadrian@foxmail.com` is a monitored mailbox that can receive and send mail. GitHub Pages does not provide email hosting.
- Add the public App Store link to the availability card on the marketing home page only after the listing is approved.
- A custom domain requires DNS configuration and a `CNAME` file; do not add `CNAME` until the domain is ready.

The site does not claim that MomeGif is currently available for download.

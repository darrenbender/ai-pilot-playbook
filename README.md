# In-House AI Pilot Playbook

A one-page companion site to my application: an eight-week plan for running an
AI pilot with an in-house legal team, with a live ROI calculator.

Live at **https://playbook.darrenbender.com**

The sample scenario and all figures are illustrative.

## How it's built

- One self-contained `index.html`. The only outside request is Google Fonts.
- No build step, no cookies, no client-side storage.

## Hosting

GitHub Pages serves the `main` branch root.

- `CNAME` holds `playbook.darrenbender.com`.
- DNS (GoDaddy): a `CNAME` record with host `playbook` pointing to
  `darrenbender.github.io`.
- Repo → Settings → Pages: turn on **Enforce HTTPS** once the certificate is
  issued.

To update the site, edit `index.html` and push to `main`.

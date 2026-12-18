# omlopa-site

Static landing page for **Omlopa™** at https://omlopa.com (GitHub Pages; `CNAME` = `omlopa.com`).
Styles and nav script are copied from `owenator-site`. Design: `omlopa-systems/docs/design/omlopa-domains.md` §4–§5 (THE-89).

- Sign up / Log in both go to `https://app.omlopa.com/login` (sign-up is a tab on that page).
- **Trademark specimen (class 42):** this page shows OMLOPA™ next to working Sign up / Log in controls.
  Capture a dated screenshot of https://omlopa.com with the URL and date visible whenever the copy changes,
  and keep the wording stable once the specimen is filed.
- Publish (merge + enable Pages) only after `app.omlopa.com` serves the app, so the buttons never point at a dead host.
- DNS (Cloudflare, DNS only): apex A/AAAA to GitHub Pages, `www` CNAME to `the-owenator.github.io`.
  Verify omlopa.com in the org's Pages settings first.

# Wine Cloud — public site

The marketing and compliance site for the Wine Cloud iOS app, served via
GitHub Pages from the `main` branch of `Winecloud-app/wine-cloud-site`.

| Path        | Purpose                                                            | Robots    |
| ----------- | ------------------------------------------------------------------ | --------- |
| `/`         | Marketing homepage (self-contained inline CSS).                    | indexable |
| `/privacy/` | App Store privacy policy (Apple-required).                         | noindex   |
| `/support/` | App Store support page (Apple-required) with FAQ + support email.  | noindex   |
| `/company/` | Company identity page for WINECLUB LTD.                            | indexable |

## Hosting

- Source: `main` branch, root.
- GitHub Pages URL: `https://winecloud-app.github.io/wine-cloud-site/`
- Custom domain: `winecloud.co.uk` (add a root `CNAME` file containing
  `winecloud.co.uk` **at the same time** as the GoDaddy DNS cutover — the
  moment the CNAME file lands, github.io URLs redirect to the domain, so
  don't commit it while the domain still points at parking).
- `.nojekyll` is present and load-bearing: without it, Jekyll would drop the
  underscore-named `_shared.css` and unstyle the subpages.
- Privacy and support carry `noindex` — they are reviewer / compliance
  surfaces. The homepage and company page are meant to be found.

## Editing

Hand-written HTML — no build step, no behavioural JavaScript (the homepage's
only `<script>` is JSON-LD metadata), no fonts or assets loaded over the
network. The homepage carries its own inline CSS; the three subpages share
`_shared.css`. Assets live in `/assets` (app screenshots, icon, favicon,
official App Store badge SVG, decor). Edit, push, and GitHub Pages picks it
up within ~60 seconds. Local preview: `node serve.js [port]`.

Brand tokens: slate-navy `#252B3B`, gold `#c4963a`, cream `#F5F0E6`,
Georgia serif display with letterspaced sans micro-labels.

## Authoritative values

- App Store listing: `https://apps.apple.com/gb/app/wine-cloud/id6766745302`
  — live since 22 July 2026, free, requires iOS 15.1 or later.
- Privacy policy dates: Effective 2 May 2026 · Updated 27 August 2026.
- Support email: `Support@winecloud.co.uk` (display capitalisation; SMTP is
  case-insensitive).
- Data controller and site operator: WINECLUB LTD, registered in England and
  Wales, company no. 14846770. Registered office: Unit 1 Betton Business
  Park, Racecourse Road, East Ayton, Scarborough YO13 9HD, United Kingdom.
  The company is deliberately surfaced on every page.

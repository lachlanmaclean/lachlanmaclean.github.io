# chillypenguin.co.nz

Static site, no build step and no dependencies. Fonts are self-hosted (SIL Open Font License), so the site makes no third-party requests.

- `/` personal home (Chilly Penguin brand: Fredoka + Nunito, blues and whites, mascot Pip in `assets/img/penguin.svg`)
- `/cityrace/` City Race page, styled from the app's Theme.swift (Rubik + DM Sans, ink/paper/route red/signal yellow)
- `/cityrace/privacy/` Privacy Policy URL for App Store Connect
- `/cityrace/support/` Support URL for App Store Connect
- `/cityrace/terms/` Terms of Use
- `CNAME` sets the custom domain for GitHub Pages

To add an app: copy an `<article class="app-card">` block in `index.html`.

Deploy on GitHub Pages: put these files at the root of the lachlanmaclean.github.io repo, then point the domain's DNS at GitHub Pages
(apex A records 185.199.108.153, .109.153, .110.153, .111.153 and a `www` CNAME to lachlanmaclean.github.io) and tick "Enforce HTTPS".

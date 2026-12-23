# Zohara OS website

A static site: plain HTML and CSS plus one small script for the scroll rail, the theme switch and the phone menu. No build step
to deploy, no libraries, no external fonts or third-party trackers. Presses of the Download link
are counted by Zohara's own counter (time only, no cookies or IP addresses; `zohara-updates-system/download-counter`;
numbers: https://publicasiaserver.duckdns.org/stats). The pages work with JavaScript turned off.

    index.html      the home page (one long page with a scroll rail)
    settings.html, store.html, games.html, link.html, agent.html, welcome.html, development.html   one page per app
    style.css       styles (a dark "blueprint" look; colours come from the logo: #0B0E14, #E8ECF1, #5FD4D4; light theme included)
    site.js         the rail on the right edge, appear-on-scroll, dark/light switch, phone menu, download count (no libraries)
    tools/make_pages.py   writes the eight HTML pages from the text in it, so header, footer and rail match everywhere.
                    Edit the text there, run `python3 tools/make_pages.py`, commit the generated pages. Bump V in it when
                    style.css or site.js change (the pages link them with ?v=V so browsers fetch the new files).
    404.html        not-found page
    assets/logo.svg the Zohara logo (copied from zohara-profile/airootfs/usr/share/pixmaps/zohara-logo.svg)
    assets/img/     screenshots, WebP. Since the 1.1 release they are real captures from the owner's laptop (hero, Store,
                    Settings pages, Start menu); only the Wi-Fi name on settings-home.webp is blurred

Preview locally: `python3 -m http.server 8080` in this folder, then open http://localhost:8080.

## Hosting

The main address is **https://zohara-website.onrender.com/** (Render, static site). Settings used: repository
`zohara-website`, branch `main`, Root Directory empty, Build Command empty, Publish Directory `./`. Every push to
`main` redeploys. `index.html` has a `canonical` link and `og:` URLs pointing at that address; change them if the
address changes (for example when a custom domain is added in Render's settings).

The same repository is also published on GitHub Pages at https://zohaib8090.github.io/zohara-website/ (Settings >
Pages > branch `main`, folder `/`). Nothing on the page depends on the host: all links are relative and
`404.html` is self-contained. Switch Pages off if a second copy is not wanted.

## Keeping it true

- The host (Render) keeps serving a file after it is deleted. To take something off the site, **replace** it: that is why
  `desktop.html` only sends visitors on, and `assets/img/zohara-desktop.webp` is a copy of the Plasma picture.
- The main pages show Zohara OS as it is, with Plasma screenshots. No pictures of the unfinished Zohara Desktop anywhere;
  early work is mentioned only on `development.html`.
- The name carries **&trade;**, never the registered sign &reg;: "Zohara" is not a registered trademark. Use &reg; only if and where it
  becomes registered.
- Every claim on the page was checked against the repositories or in the VM. Update the download section when
  a direct ISO link exists, and the requirements table if the README's requirements change.
- Screenshots: retake them when the look changes. Look at every picture before it goes on the page: a capture shows every window of
  the desktop and the Wi-Fi name, device names and Bluetooth devices in Settings. Convert to WebP 1280 wide (`Pillow`, quality about 84).
  The Start menu picture shows the owner's pinned taskbar apps (the owner chose to keep it).

## License

Copyright (c) 2026 Zohaib Baig. Released under the [MIT No-AI License](LICENSE): the MIT terms plus one restriction.
You may use, copy, change and share the site's code and text, but you may not train AI models on them or feed them to AI tools.
Because of that restriction it is not the standard MIT License and not open source by the usual definition.

Versions released before this change stay under their earlier license (MIT).

Third-party names, logos and software that appear in the screenshots (Firefox, Steam, GIMP, Brave, KDE and others) belong
to their owners and are not covered by it.

## Publishing a new ISO (what changes on the page)

Only the Download section of `index.html` changes: the `<h3>` (version and build date), the Oracle link, the size in the button,
and the SHA-256 in the "Optional: check it" step. Do it **after** the ISO is in the Oracle bucket and its public download was hashed
(see `zohara/docs/HANDOFF-2026-10-12.md`, "How the release was done"). The bucket keeps only the newest two ISOs; the SourceForge
mirror button was removed for 1.1 (add it back only when the mirror has the same build). Push to `main`, wait for Render, then compare
`sha256sum` of the live image files and check the live page text.

## Page map

Single page, `index.html`, sections in order: top (hero), `#features` (Made for people coming from Windows), `#new` (New in Zohara OS 1.1),
`#screenshots` (A look around, 15 pictures), What is inside (with `#status`), `#download`, `#requirements`, Open source (repositories).
Other files: `404.html`, `style.css`, `assets/`, `google0dfec91cc0809278.html` (Google Search Console verification), `CNAME`.

## The revamp (2026-10-15)

Built on the `revamp` branch, not on `main`, so it can be looked at before the live site changes (Render publishes `main`).
Look: dark blueprint grid, mono labels, a teal accent, and on screens wider than 1240px a rail along the right edge: a ruler, a line
that follows the page with its live percent, and the section labels, which turn into view along a curve as you reach them.
Under 1240px the rail is not drawn; with "reduce motion" the labels stay still; with JavaScript off nothing is hidden.
Pages for features that are not in the 1.1 ISO (Windows games, Java page, Zohara Link, game streaming) say so with an
"In testing" or "In development" tag. Checked with headless Chrome at 390, 820 and 1440 px, dark and light: no horizontal scroll,
no broken pictures, no dead anchors, no console errors.

## Search Console

- **Property type:** URL-prefix, `https://zohara-website.onrender.com/`. If the site later gets its own domain (the `CNAME` file), add a
  Domain property for it (DNS TXT verification) and update `SITE` in `tools/check_site.py`, the canonical and Open Graph URLs,
  `robots.txt` and `sitemap.xml`.
- **Verification already exists** through the file `google0dfec91cc0809278.html` in the site root. Do not delete or edit it, or the property
  loses verification.
- **Submit the sitemap:** Search Console, Sitemaps, enter `sitemap.xml`, Submit. `robots.txt` also points to it.
- **Request indexing:** URL inspection at the top, paste a page address, wait for the test, then "Request indexing". Do it for the home page
  and after big changes.
- **Check results:** Pages (Indexing) shows what is indexed and why anything is not; Enhancements/Experience shows structured data and
  mobile problems. Rich results come from the JSON-LD on `index.html` (WebSite, Organization, SoftwareApplication).
- **Before every push:** `python3 tools/check_site.py` (links, anchors, titles, descriptions, canonicals, JSON-LD, sitemap). When pages change,
  update the `lastmod` dates in `sitemap.xml`.

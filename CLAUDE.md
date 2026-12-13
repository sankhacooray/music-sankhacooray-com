# music.sankhacooray.com

Single-file site (`index.html`, all CSS/JS inline) on GitHub Pages: pushing `main` deploys. See README.md.
Videos use a click-to-load YouTube facade: the poster is a local WebP in `thumbs/yt-<id>.webp`
(16:9 crop of the YouTube thumbnail); add new videos the same way rather than embedding an iframe.

## SEO
<!-- seo-profile applied: 2026-12-11 -->
Head meta, JSON-LD (WebSite, Person, two VideoObject, the ItemList of eight projects) and the h1 follow
the SEO Studio profile in `../.seo-studio/music-sankhacooray-com/profiles/`. Keep them in step with it.
- `sitemap.xml` lists only `/` today. Add `/stage/sisi-arundathee-2015/`, `/compositions/nil-ahasa-sara/`
  and `/projects/` as real directories with their own `index.html` (never hash routes) when they ship,
  each with a `lastmod`, and give each one its own JSON-LD.
- `robots.txt` allows everything and names the sitemap.
- IndexNow key file: `f4e4baa61349f8b2b20c68807e51219d.txt` (same key as the other suite sites). After a
  deploy, optionally ping
  `https://api.indexnow.org/indexnow?url=https://music.sankhacooray.com/&key=f4e4baa61349f8b2b20c68807e51219d`.
- `#scn-apps` ships static sibling `<a href>` chips (`.apps-fallback`); `sankha-apps.js` replaces them
  once it loads, so the suite links exist without JS.
- Not done yet: Search Console / Bing verification, and the content work the profile asks for (the three
  entity pages, richer project-card anchor text, filling in "Media coming soon").

## Lighthouse
<!-- lighthouse-optimized: 2026-10-31 -->
Baseline (mobile): performance 56, accessibility 100, best-practices 96, SEO 100.
Fixed: the two YouTube iframes (~2 MB of player JS, Roboto without font-display, third-party cookie issues) became click-to-play facades with local WebP posters; Google Fonts load non-blocking with preconnects; project thumbnails and the FL Studio logo served as WebP (logo resized to 52px and lazy).
Left: the screen-fit layout's forced reflow is inherent to measuring section heights (already batched in one rAF); gtag/shared-script findings handled centrally; GitHub Pages can't set cache headers. Original JPG thumbs are kept in case other sites link to them.

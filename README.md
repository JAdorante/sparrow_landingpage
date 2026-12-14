# Ravenry landing page

Company site for Ravenry, served at ravenry.us. One static file, no build step.

- `index.html` is the whole site: a single scrolling page (hero, problem, system, principles, company, contact) plus the privacy policy.
- Section links are plain anchors: `#product`, `#principles`, `#company`, `#contact`. The privacy policy is at `#/privacy`. The old routes `#/how`, `#/device`, and `#/partners` still resolve to the matching section.
- The architecture diagram is inline SVG, drawn twice: a wide version for screens 1040px and up, and a portrait version below that. Change both when the diagram changes.
- Fonts (Archivo, Newsreader, JetBrains Mono) load from Google Fonts. Everything else is inline.
- Contact is a `mailto:` link to contact@ravenry.us. The site collects nothing.
- The footer LinkedIn link stays hidden until `LINKEDIN_URL` is set near the top of the script.
- `images/ravenry-og.png` is the link preview image (1200×630).
- The Sparrow film plays as a muted loop under the hero. `media/` holds a light cut and a dark cut, and the page picks the one that matches the theme. It stays hidden with reduced motion, without JavaScript, or when the browser refuses autoplay.

`sparrow-film/` holds the film's source (Remotion). The rendered cuts in `media/` are what the page serves.

To preview locally, open `index.html` in a browser or serve the folder with any static server.

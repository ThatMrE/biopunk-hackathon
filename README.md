# Biopunk Lab

Static site for the Biopunk biohackathon movement: get paid to build biology. No PhD. No entry fee.

**Live:** [https://biopunk.io](https://biopunk.io)

Part of the Biopunk ecosystem: [https://biopunk.community](https://biopunk.community)

Pure HTML + CSS. One shared stylesheet. No build step. No dependencies. Fonts load from Google Fonts over CDN.

## Pages

| File | Page |
|------|------|
| `index.html` | Home — hero, format, tracks, prizes, the lab, past editions, partners |
| `format.html` | The two-weekend + lab-week format, in depth |
| `tracks.html` | Challenge tracks (AI × cognition, longevity, biosensors, biomanufacturing, DeSci, open hardware) |
| `host.html` | Host-your-own playbook (14 sections: timeline → website scaffold) |
| `manifesto.html` | Why Biopunk — the iGEM contrast + portfolio-in-biology thesis |
| `get-involved.html` | The crew, the tribunal (judges), host candidates, partners, join |
| `faq.html` | FAQ for builders, hosts, and sponsors |
| `styles.css` | Shared stylesheet (the whole design system) |
| `404.html` | Themed not-found page |

Links inside the site are relative, so a local server and the production domain serve the same files.

## Preview locally

```bash
python3 -m http.server 8080
# then visit http://localhost:8080
```

## Deploy

The live site is on Netlify at [https://biopunk.io](https://biopunk.io).

- `netlify.toml` — publish directory `.`, empty build command, and the security headers.
- `vercel.json` — clean URLs, no trailing slash, if you deploy the same files on Vercel.

Build command: none. Publish directory: `.`

The host signup form posts to Netlify Forms (`biohackathon-signup`).

## License

MIT. Copyright 2026 Elliot Roth. See [LICENSE](LICENSE).

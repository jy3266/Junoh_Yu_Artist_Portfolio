# Junoh Yu — Artist Portfolio

Bilingual (한국어 / English) portfolio site for **Junoh Yu (유준오)**, transdisciplinary
visual and installation artist, educator, and creative technologist.

Live: https://www.junohyu.com/

## Structure

```
index.html            Home — intro, every work as a photo tile, categories, bio, contact
work.html             One work: caption column + every photo (work.html?w=<slug>)
interactive.html      Interactive Media (2021—)
installation.html     Installation (2014—)
performance.html      Performance (2014—)
vr.html               VR-Hotline trilogy (2021—)
art-tech.html         Rebreathe (리브리드) — art & tech platform work
teaching.html         Teaching (교육) — courses, student work, exhibitions
teaching-*.html       One page per university (skku, cju, dyu, hyu), from assets/js/archive-*.js
about.html            Full artist statement
cv.html               Curriculum vitae
contact.html          Contact

assets/css/style.css  All styling
assets/js/data.js     ALL CONTENT — works, bio, CV, UI strings (ko + en)
assets/js/site.js     Language switching, tiles, work page, full-screen swipe viewer
assets/img/works/     Artwork photography, one folder per work
assets/docs/          Downloadable portfolio PDF
```

No build step, no dependencies. Plain HTML/CSS/JS served straight from GitHub Pages.

## Editing content

Everything editable lives in **`assets/js/data.js`**. Nothing else needs to change.

### Add a new work

1. Create `assets/img/works/<slug>/` and add images named `01.jpg`, `02.jpg`, …
   (JPEG, up to 3000px on the long edge — the viewer shows them full screen).
   Also put a 1400px copy of each at `assets/img/works/<slug>/t/01.jpg`, …:
   the tiles load those, so a page of tiles stays light.
2. Add an entry to the `works` array:

```js
{
  slug: "my-new-work",          // must match the folder name
  cat: "installation",          // interactive | installation | performance | vr | arttech
  year: "2026",
  images: 3,                    // how many files are in the folder
  cover: 1,                     // optional — which image to use as the thumbnail
  title:      { ko: "제목",  en: "Title" },
  venue:      { ko: "전시명, 기관", en: "Exhibition, Institution" },   // optional
  dimensions: "100 × 100 × 200 cm",                                    // optional
  materials:  { ko: "재료…", en: "Materials…" },
  video:      "https://youtu.be/…"                                     // optional
}
```

A work can also split its photos into groups — the piece itself, then the research
behind it. `groups: [{ from: 6, label: { ko, en }, note: { ko, en } }]` puts a short
heading (and an optional paragraph) above photo 6 on the work page.

Any field written as `{ ko, en }` switches with the language toggle. A field written as a
plain string (like `dimensions`) is shown as-is in both languages.

### Edit the bio, CV, or interface text

- Artist statement → the `bio` object (`ko` and `en` arrays, one string per paragraph).
- CV → the `cv` object (`education`, `teaching`, `juries`, `awards`, `exhibitions`, `publications`).
- Buttons, section headings, nav labels → the `ui` object at the top of the file.

### Change the default language

The site remembers each visitor's choice in `localStorage`, and falls back to their
browser language. To force a default, edit `readStoredLang()` in `assets/js/site.js`.

## Local preview

Open the folder with any static server, e.g.:

```bash
npx serve .          # or: python -m http.server 8000
```

Opening the files directly with `file://` will not work — the pages load `data.js`
and images by relative path.

## Deploying

Pushing to `main` publishes automatically via GitHub Pages (Settings → Pages → Deploy
from branch → `main` / root). `.nojekyll` is present so no files are skipped.

---

© 2026 Junoh Yu. All rights reserved.
Artwork images and text are the property of the artist.

## After editing CSS or JS — bump the version stamp

GitHub Pages tells browsers to cache assets for 10 minutes, so an edit to
`data.js`, `site.js`, or `style.css` may not show up for returning visitors.
Every page links those files with a `?v=N` stamp. After an edit, bump the
number everywhere:

```bash
# from 7 to 8, for example
sed -i 's/?v=9/?v=10/g' *.html
```

Then commit and push. Image files never need this — a new artwork goes in a
new folder, so its path is new anyway.

## Editing the Teaching page

`teaching.html` is driven by the `teaching` object in `assets/js/data.js` —
the archive URL, each university, its courses, and the team counts. The
headline figures (universities / courses / works) are computed from that
object, so they stay correct on their own when you add a course.

## Custom domain (www.junohyu.com)

The site is served at https://www.junohyu.com/. The `CNAME` file in the repo root
(one line, `www.junohyu.com`) tells GitHub Pages to answer for it; the old
`jy3266.github.io/Junoh_Yu_Artist_Portfolio/` address redirects there. Do not delete it.

The domain is registered at Squarespace (Domains → junohyu.com → DNS). The
"Squarespace Defaults" preset was removed (the old Squarespace site "JUNO" still exists
in Squarespace, just not on this domain), "Squarespace Domain Connect" is left as it is,
and these custom records point the domain at GitHub Pages:

| Host | Type  | Data |
|------|-------|------|
| www  | CNAME | `jy3266.github.io` |
| @    | A     | `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` |
| @    | AAAA  | `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153` |

`junohyu.com` without `www` lands on GitHub and is redirected to `https://www.junohyu.com/`.
HTTPS is enforced in Settings → Pages.

To undo: delete the custom records, ADD PRESET → "Squarespace Defaults", and remove `CNAME`.

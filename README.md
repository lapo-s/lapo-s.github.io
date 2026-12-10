# lapo-s.github.io

Personal website of Lapo Santarlasci — plain HTML/CSS, no build step.

## Deploy
1. Create a public GitHub repo named exactly `lapo-s.github.io` (account `lapo-s`).
2. Upload `index.html`, `robots.txt`, `sitemap.xml`, `.nojekyll` and the `assets/` folder to the repo root.
3. Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
4. Live in ~1 minute at https://lapo-s.github.io/

## Update
- Text: edit `index.html` (sections: Research & work, CV, Sailing, Contact).
- Photo: replace `assets/portrait-full.jpg` (hero) and `assets/portrait.jpg` (link previews).
- CV: replace `assets/CV_Lapo_Santarlasci.pdf`.
- New paper: copy one `<li>` in the `.work` list (keep newest first).

## Privacy notes
- Fonts are self-hosted in `assets/fonts/` (SIL Open Font License) — the site makes no third-party requests.
- The email address is assembled by JavaScript and never appears in the HTML source.
- Photos are stripped of EXIF/GPS metadata. Strip new photos before uploading.

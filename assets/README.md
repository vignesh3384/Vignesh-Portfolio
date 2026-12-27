# Assets

Binary assets for the portfolio:

- `images/profile.jpg` — profile photo shown in the hero
- `Vignesh-E-Senior-Data-Engineer-Resume.pdf` — downloadable résumé

## Current status

These files are **not yet in the repo** — the upload tool used to publish this
project only supports UTF-8 text files, so the photo and résumé are embedded
as data URIs instead (photo in `index.html`, résumé in `js/main.js`). The site
works fully as-is.

## Switching to real files (optional)

1. Drag `profile.jpg` into `assets/images/` and the résumé PDF into `assets/`
   on GitHub (Add file → Upload files), or commit them with git.
2. In `index.html`, replace the `<img src="data:image/jpeg;base64,...">` with
   `<img src="assets/images/profile.jpg" ...>`.
3. In `js/main.js`, replace the `RESUME_PDF_DATA_URI` value with
   `"assets/Vignesh-E-Senior-Data-Engineer-Resume.pdf"`.
